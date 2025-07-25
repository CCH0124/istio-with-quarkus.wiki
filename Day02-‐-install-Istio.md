```bash
k3d cluster create -c config.yaml  --servers-memory 2G --agents-memory 2G
```

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
```


```bash
helm install istio-base istio/base --version 1.23.2 -n istio-system --create-namespace --wait # CRD
helm install istiod istio/istiod --version 1.23.2 -n istio-system --create-namespace --wait # Istio Daemon
helm install istio-ingressgateway istio/gateway -n istio-system --wait
```

1. `istio/base` 其中包含叢集範圍的自訂資源定義（CRD）
2. 以下是安裝成功後應有的狀態

```bash
$ helm -n istio-system ls
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
istio-base      istio-system    1               2025-07-20 16:07:08.712564759 +0800 CST deployed        base-1.26.2     1.26.2
istiod          istio-system    1               2025-07-20 16:07:17.754103083 +0800 CST deployed        istiod-1.26.2   1.26.2
```

```bash
$ kubectl -n istio-system get pods
NAME                      READY   STATUS    RESTARTS   AGE
istiod-674559ccfd-mcqth   1/1     Running   0          108m
```

Istiod 組件是整合的控制平面二進位文件，它封裝了 Pilot、Galley、Citadel 和 Sidecar 注入器的功能。這些服務的職責：
- Pilot：負責服務發現、負載平衡和路由，程式化 Envoy 代理。
- Galley：負責配置的驗證、攝取和分發。
- Citadel：負責憑證管理、身分識別和安全相關功能。
- Sidecar Injector：負責在 Pod 建立時自動將 Envoy sidecar 代理注入到應用程式 Pod 中。

>其中的「d」代表 daemon

透過將這些功能整合到單一的 istiod 元件中，Istio 顯著減少了控制平面的複雜性。

**出現的歷史背景與原因**

Istio 在設計之初，其控制平面本身就被建構成一組微服務，遵循了現代雲原生應用程式的模式。這些獨立的元件（如 Pilot、Galley、Citadel、Mixer）各自為政，期望透過微服務的優勢來實現特定的目標。然而，隨著 Istio 在現實世界中的應用，開發團隊和使用者意識到這種微服務架構在控制平面層面帶來了不必要的複雜性和「成本」。
以下是促使 Istio 團隊將控制平面整合為 istiod 的「複雜性成本」：
1. 語言單一性：儘管微服務通常能讓不同團隊使用不同的語言開發，但 Istio 控制平面所有元件都是用 Go 語言編寫的。這意味著在語言多樣性方面沒有獲得微服務帶來的好處。
2. 單一團隊管理：在絕大多數 Istio 安裝中，所有控制平面元件都是由同一個團隊或個人安裝和操作的。儘管這些元件在開發上是獨立的，但對於使用者而言，它們並非作為獨立的託管服務提供。這種內部開發團隊的劃分對使用者來說，反而增加了複雜度。
3. 版本同步發布：Istio 控制平面中的所有元件始終以相同的版本同時發布。從未測試或支援過運行不同版本的元件（例如，Citadel 和 Pilot 不同步），這使得獨立版本控制的優勢無從體現。
4. 獨立擴展價值有限：在 Istio 1.5 中，控制平面成本主要由一個功能主導：為資料平面提供 Envoy xDS API。其他功能的邊際成本很低，這意味著將這些功能獨立擴展的價值非常小。
5. 安全邊界不足：微服務的一個優勢是能夠維護不同的安全角色和邊界。然而，Istio 的多個微服務（如 sidecar 注入器、Envoy 啟動程式、Citadel 和 Pilot）擁有幾乎相同的權限來更改代理配置。因此，利用其中任何一個服務都會造成幾乎相同的損害。此外，所有元件預設安裝在相同的 Kubernetes 命名空間中，提供了有限的安全隔離。
基於上述原因，Istio 團隊決定將這些功能統一到單一的 istiod 二進位檔中。

**帶來的益處**

整合為 istiod 帶來了多方面的顯著優勢，特別是在管理和維護 Istio 服務網格方面：
1. 更簡單的安裝：減少了 Kubernetes 部署和相關配置的需求。在最簡單的情況下，只需啟動一個 Pod 即可啟動 Istio 控制平面，並啟用所有功能。
2. 更簡單的配置：許多之前用於協調控制平面元件的配置選項不再需要。您也不再需要更改叢集範圍的 PodSecurityPolicy 來部署 Istio。
3. 更簡單的 VM 使用：將工作負載添加到網格中，現在只需安裝一個代理和生成的憑證。該代理只連接到一個服務。
4. 更簡單的維護：安裝、升級和移除 Istio 不再需要複雜的版本依賴和啟動順序。例如，升級時，只需啟動一個新的 istiod 版本與現有控制平面並行運行，進行金絲雀部署，然後將所有流量轉移過去。
5. 更簡單的擴展：現在只有一個元件需要擴展，簡化了擴展操作。
6. 更簡單的除錯：元件減少意味著更少的跨元件環境除錯。
7. 啟動時間縮短：元件不再需要按照定義的順序相互等待啟動。
8. 資源使用減少，響應速度提高：元件之間的通訊得到保證，並且不受 gRPC 大小限制的影響。快取可以安全共享，從而減少資源佔用。
需要注意的是，雖然 istiod 帶來了巨大的管理和維護效益，但對於日常使用 Istio 的使用者來說，它不會改變配置網格所使用的任何 API。這意味著您現有的流程將保持不變。

**與其他相關元件**

雖然 istiod 整合了大部分控制平面功能，但 istio-agent 仍然是一個獨立的元件，它在每個 Pod 中運行，負責安全地將配置和密碼傳遞給 Envoy 代理，幫助每個 sidecar 連接到網格。過去作為 DaemonSet 運行的每個節點功能也已整合到這個每 Pod 代理中。在 ambient 模式下，istiod 與節點層級的 ztunnel 代理協同工作。
總而言之，istiod 是 Istio 服務網格的「中央大腦」，它接收您的配置，處理所有與服務發現、安全策略和流量管理相關的邏輯，然後將這些指令有效地傳達給資料平面（由 Envoy 代理或 ztunnel 組成），確保您的微服務應用程式以受控、可觀察和安全的方式進行通訊。
您可以將 istiod 想像成一座複雜交響樂團的指揮。過去，這個樂團有許多獨立的指揮，每個指揮只負責一部分樂器，雖然他們都努力協調，但需要額外的努力來確保他們彼此同步、不衝突，並且資源有效利用。現在，istiod 就像是一位經驗豐富的總指揮，他精通所有樂器的特性，能夠一次性地統籌整個樂團的演奏，從而使樂團的排練（安裝、配置、維護）變得更有效率、更和諧，並最終奏響出更美妙（更穩定、高性能）的樂章，而台下的聽眾（服務使用者）則能享受到一致的音樂體驗。


[istio | blog | istiod](https://istio.io/latest/blog/2020/istiod/)