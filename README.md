> [章節列表](#章節規劃)

## 入門 Kubernetes

![k8s-icon](./pic/readme/k8s-icon.png)

Kubernetes 是目前最流行的 Container Orchestration 系統，不過學習曲線在初期相當陡峭，而這個系列將會帶著初學者從認識 Kubernetes 開始，最終培養出足夠通過 CKA 的基礎能力。 

文章內容會假設讀者從來沒有碰過 K8s，內容都是非常基礎的概念與操作，開頭將會從 K8s 的基礎概念開始介紹，並搭配實作來介紹不同的操作應用，最後在附錄分享 [CKA 的考試技巧與心得](./附錄/CKA%20攻略：我是如何滿分一次通過的？.md)。

> [為何使用 CKA 入門 Kubernetes ?](#用-cka-入門-kubernetes)

本系列共 31 篇文章。讀者一天讀一篇，一個月內可以讀完。內容聚焦於 CKA 的考試範圍。考試範圍以外的內容，可以參考另一個 repo：[Kubernetes notes](https://github.com/michaelchen1225/Kubernetes-note)


今天的內容會先介紹「雲原生」的概念並銜接到 Kubernetes 的起源與發展，最後簡單介紹章節規劃。

### 前言

讓我們從「雲原生 (Cloud Native)」開始談起。

根據 CNCF(Cloud Native Computing Foundation) 的[定義](https://github.com/cncf/toc/blob/main/DEFINITION.md)，雲原生是一套開發與部署「應用程式」的做法。開發與部署的方式是規模化、可程式化、**可重複**的。部署的環境可以是公有雲、私有雲或混合雲。

雲原生常用的技術與架構有**容器 (container)**、**微服務 (microservices)** 和服務網格 (service mesh)。
  
總之，雲原生並不是一項技術，而是一個「生態」，該生態以容器技術為核心，發展出各式各樣的服務架構與技術，而企業則在雲端環境挑選合適的技術與服務架構，部署穩定、可擴展的應用服務給使用者。

那為什麼最近雲原生變成了一個熱門的「buzzword」呢？容器又是用來幹嘛的？容器與微服務的關係是什麼？CNCF 又是什麼來頭？

要回答這些問題，就得來談談伺服器與服務架構的演進了。

## 從實體機到容器

我們先想像一個情境：我們正在開發一個 Web API，用來查詢會員資料。

程式寫好後通常不會直接上線，而是依序經過以下三種環境：

* **開發環境**：工程師自己的電腦。工程師在這裡寫程式，並做初步的測試。
* **測試環境**：模擬正式環境的伺服器。QA 人員或自動化測試在這裡驗證功能。
* **正式環境(Production)**：提供服務給使用者的伺服器。

理想上，同一份程式在三種環境的表現應完全相同。但在早期的「實體機」時代，維運人員照著安裝文件(SOP)，一台一台手動安裝伺服器的執行環境。這種做法造成以下問題：

* 測試環境裝的是 Python 3.10，正式環境還是 3.8。某個新語法在測試環境沒有問題，到了正式環境就報錯。
* 工程師在開發時升級了某個套件，但沒有更新安裝文件。結果，正式環境的套件還是舊版。
* 為了省錢，公司在一台伺服器上執行多個 APP。A 和 B 需要的套件版本不同。升級 A 的套件時，B 就會壞掉。

這些差異最後都會變成經典的 "It works on my machine" 問題：

![it-work-on-my-machine](./pic/readme/works-on-my-machine.jpg)

為了讓不同的 APP 互不干擾，後來出現了「**虛擬機(VM)**」。虛擬化技術可以把一台實體機切成多台 VM。每個 APP 在自己的 VM 中執行，所以升級 A 的套件不會影響 B。

> 實務上，公司通常用虛擬化平台管理大量的 VM，例如 VMware vSphere 和 Proxmox。公司也可以直接在雲端平台上建立 VM，例如 AWS 和 GCP。

不過，VM 還是模擬了「一整台電腦」。每台 VM 都有自己的作業系統。這造成以下問題：

* APP 用不到作業系統中的很多功能，但這些功能還是會占用 CPU 與記憶體。
* 維運人員必須替每台 VM 更新作業系統，並修補安全漏洞。VM 越多，這些工作就越多。
* VM 裡的套件還是靠人工安裝時，執行環境不一致的問題還是會發生。

所以後來出現了**容器**。

容器只打包「APP 本身」和 APP「相依的執行環境」，例如 Python 3.10 和需要的套件。容器不包含整個作業系統，所以比 VM 輕量得多。

在容器的時代，上線的流程會用到 3 個名詞：

* **CI(Continuous Integration)**：自動建置與測試程式的流程。
* **image**：CI 把程式碼和執行環境打包後的成品。
* **image registry**：存放 image 的倉庫，例如 Docker Hub 和 Harbor。

上線的流程通常如下：

1. 工程師把程式碼推上 Git。
2. CI 把程式碼和執行環境打包成 image `member-api:1.4.0`。`1.4.0` 是版本號。
3. CI 把 image 推到 image registry。
4. 測試環境從 image registry 拉下 `member-api:1.4.0` 並執行，用來驗證功能。
5. 測試通過後，正式環境拉下**同一個** `member-api:1.4.0` 並執行。

這裡的重點是：測試環境驗證過的 image，就是正式環境執行的 image。兩個環境只有「設定」不同，例如資料庫位址和帳號密碼。

> 把設定從 image 中抽出來，存放在環境變數或設定檔中，是相當常見的做法。

綜合以上，容器帶來以下好處：

* **輕量化**：同一台伺服器上的容器，共用這台伺服器的作業系統。容器只打包 APP 需要的東西，所以比 VM 小得多。每台伺服器上，維運人員只維護一套作業系統。

* **統一執行環境**：開發環境、測試環境和正式環境執行的都是同一個 image。「測試過的」就是「上線的」，所以 "It works on my machine" 的狀況大幅減少。

* **容易轉移與退版**：把 APP 搬到另一台伺服器時，在新伺服器上拉下 image 並執行即可。新版本出問題時，改回上一版的 image 就能退版，例如 `member-api:1.3.0`。

* **隔離不同 APP**：同一台伺服器上的 A、B 兩個 APP，各自帶著自己的套件版本。升級 A 的套件時，B 不會受到影響。

> 以演進的方向來看，服務的執行環境正在朝著「輕量、獨立」的方向前進。

![deployment-evolution](./pic/readme/deployment-evolution.png)

([圖片來源](https://kubernetes.io/docs/concepts/overview/))

看完上述介紹後，如果對於容器概念還是不太熟悉的讀者可以參考[這部](https://www.youtube.com/watch?v=ZKdlglAxr7g)影片，看完後相信會更加了解「容器」這項技術的概念與優點。

## 從單體式到微服務

而容器的出現，則讓微服務架構的實踐更加如魚得水。

在以前單體式架構的時代，所有功能都寫在同一個單元，雖然開發上較方便且直覺，但一旦某個小功能出錯可能會牽連到整個服務，且除錯、新增或刪除功能、版本更新時除了會影響整個服務之外，光是單元測試就要花不少時間。

而微服務的設計理念則是：

> 將服務中的每個小功能**獨立**出來，每個小功能彼此之間互相溝通、配合，對外看起來是一個服務整體，實際上則可以獨立的撰寫、除錯、部署、更新，在新增/刪除功能時也不用擔心影響到其他功能與整體服務。

![microservices](./pic/readme/microservices.png)

> [圖片來源](https://microservices.io/patterns/microservices.html)

容器的出現正好與微服務的設計理念不謀而合，將小功能打包成獨立的容器，完美的實現了微服務之間的「獨立性」，再搭配**雲端平台**各種的部署、監控服務，「雲原生」就成為了現在大家常聽到的熱門詞彙了。

講了那麼多，那剛開始提到的 CNCF 又是什麼來頭？CNCF 是一個由 Linux 基金會於 2015 年成立的組織，成員包括了 Google、IBM、Microsoft、AWS、Intel 等等，其宗旨為推廣雲原生技術的發展，用一句他們官網上的話來說就是：

> “Make cloud native computing ubiquitous…”  (讓雲原生無所不在)

但隨著容器、微服務架構、雲原生概念的興起，容器的使用數量也越來越多、規模也越加龐大。在傳統容器技術的架構下，管理大量的容器會面臨一些挑戰與問題，例如：

* **負載問題**：以 Docker 為例，容器都是跑在「有安裝 Docker」的**單一主機**上，但單一主機無法負荷大量的容器。

* **跨主機通訊**：用多台主機把大量的容器跑起來(分散式系統)後，容器之間要怎麼互相連線？
  * 同一台主機上：接在同一個 Docker 網路(bridge)的容器，可以直接互連。
  * 不同主機之間：Docker 網路只存在於主機內，A 主機的容器無法直接連到 B 主機的容器。只能把容器的 port 對應到主機的 port，再記住「哪個服務在哪台主機的哪個 port」，或是另外架設跨主機的網路(ex. overlay network)。
  * 容器重建後，IP 可能會改變，呼叫它的一方也得跟著改設定。

* **容器調度**：在分散式系統的架構下，該如何選擇資源充足的主機來部署新容器？若某台主機的資源已經不夠用了，該如何將上面的部分容器遷移至其他主機？

* **版本更新**：當容器中的 image 需要更新時，如何在不影響使用者的前提下，有效率的完成更新(ex. zero downtime)？

* **容器監控**：如何有效的監控所有主機、容器的狀況？若發現容器壞了該如何復原？

上述的問題可說是分散式架構中，容器化應用的痛點。

核心問題在於，傳統容器引擎只負責「單一主機」上的容器，開發人員就得自行協調、設定、管理不同主機上的大量容器，管理難度相當高。這時，如果能有一個「一站式」的容器管理平台該有多好？

因此在 2014 年，Google 開源了 **Kubernetes**。

## 什麼是 Kubernetes？

如果用一句話介紹 Kubernetes，就是：**容器編排(orchestration)系統**。

「Orchestration」可能乍看之下有點抽象，這裡以「交響曲」樂隊來舉例說明：

* 樂隊的演出時，觀眾的聽感為一個整體，也就是交響曲，例如「貝多芬的第七號交響曲」。
* 在同一首交響曲中，會使用到不同的樂器，不同的樂器要負責的 part 也不同，所以各樂器都會有自己的「樂譜」。
* 樂隊會由指揮家來領導，指揮家得先理解交響樂的整體編排架構，才能指揮不同樂器和諧的演出，最終帶給觀眾一個完整、美好的聽覺體驗。
* 而這些都來源於貝多芬寫曲時的「編排」。

上述「交響曲」的例子可以這樣對應到「容器化應用」的場景中：

* 貝多芬：開發人員
* 第七號交響曲：提供給使用者的服務
* 各類樂器：提供不同功能的容器
* 各類樂譜：不同容器的 image
* 指揮家：Kubernetes

> 如果沒有 Kubernetes，就好像貝多芬沒有指揮家，就又得編曲又得指揮，光想就很累人。

換到應用服務的場景來說，如果開發人員對於整體的容器編排(ex.容器定義、排程、調度、監控、安全性管理、資源分配、網路配置、故障處理...)已經做好規劃，只需要針對「容器編排(container orchestration)系統」做一些設定，就能**自動**完成這些目標，進而更有效率的提供使用者該有的服務。


> Container orchestration 的核心目標：自動的「維持」開發者規劃好的期望狀態。

總而言之，Kubernetes 是一個開源的**容器編排(orchestration)系統**，用於部署、擴展和管理「容器化應用服務(containerized applications)」。

在目前微服務的架構下，可能有成百上千個容器，而這麼多容器該如何有效的管理，在目前 Kubernetes 就是最主流的解決方案。又因為 K 到 s 之間有 8 個字母，Kubernetes 常被簡稱為 K8s。

針對前面提到的五個痛點，K8s 的解法如下：

* **負載問題 → 把多台主機當成一台用**
  * K8s 把多台主機組成一個叢集(cluster)，開發人員只要對 K8s 下指令，不必逐台登入主機管理。
  * 容器不夠用時，可以用一個指令、或依 CPU 使用率自動增減容器的數量(**水平擴展**)。

* **跨主機通訊 → 跨主機的容器網路**
  * 每個 Pod(K8s 中執行容器的最小單位，後面章節會介紹)都有一個在整個叢集內唯一的 IP。
  * 不論在不在同一台主機上，Pod 之間都能直接用這個 IP 互連，不需要像 Docker 那樣把 port 對應到主機上。
  * Pod 被替換後，新的 Pod 會拿到新的 IP。所以 K8s 另外提供 **Service**：
    * Service 有固定的 IP 與名稱(DNS)，呼叫端只要記住 Service 的名稱，不用管 Pod 跑在哪台主機。
    * Service 會把流量分散到背後的一組 Pod 上(**負載平衡**)。
  * 這套跨主機的 Pod 網路，大多交由「CNI plugin」來實作，後面章節會介紹。

* **容器調度 → 自動排程**
  * 開發人員告訴 K8s 每個容器需要多少 CPU 與記憶體，K8s 就會挑選資源足夠的主機來執行。
  * 主機的記憶體或磁碟不足時，K8s 會停掉上面的部分容器，再建立新的容器來替代，一樣挑選資源足夠的主機來執行。
  * 注意：K8s 不會把執行中的容器「搬」到別台主機，而是停掉舊的、建立新的(前提是容器交給 Deployment 這類的物件管理，後面章節會介紹)。

* **版本更新 → 自動化部署與回滾**
  * 當應用程式需要更新時，K8s 會「逐步」的更新這些應用，並確保應用程式的運行狀態符合你的期望。
  * 如果這些更新有問題，K8s 也能依照你的需求回滾到以前的版本。

* **容器監控 → 自我修復**
  * 容器故障、或沒有通過開發人員自訂的健康檢查時，K8s 會重啟或替換掉這些容器。
  * 在容器準備好之前，K8s 不會把流量導向它。
  * 至於監控數據的收集與呈現，則可以搭配開源生態中的各種監控工具(下面會提到)。

上述這些能力並不是 K8s 獨有。例如，AWS 的 Amazon ECS 也是一套容器編排服務，它的 Service Auto Scaling 功能同樣能依照 CPU 或記憶體的使用量，自動增減 task（一組容器）的數量。

但 ECS 是 AWS 自家的服務，而 K8s 有一個重要特點，就是「開源」。

K8s 累積了相當龐大且活躍的開源生態，其中各種的插件與應用涵蓋了各式各樣的範圍，例如偏向底層的「Container Network Interface Plugin」，到「監控(Monitoring)」的各種 solution，使用者都能自行挑選。

在應用場景上，Kubernetes 可用於前面提到的「微服務」，或是 CI/CD 等 DevOps 環境中。雖然 Kubernetes 起源於雲原生，但也可以部署在本地環境中，在部署環境的選擇上也有相當的彈性。

從 plugin、solution、部署環境的高彈性選擇中不難看出，K8s 不會被某個雲端平台綁死，在轉換部署環境的陣痛期會比較短，這或許也是主流雲端平台都會提供 K8s 服務的原因之一。

## 用 CKA 入門 Kubernetes

CKA 是一張證照，全稱為「Certified Kubernetes Administrator」，針對「管理 Kubernetes」進行考核。

雖然 Kubernetes 是一個超級深水區，但 CKA 的考試範圍都是 K8s 的基本操作，因此，「考取 CKA」並不代表精通了 K8s，但卻是一個「入門 K8s」的不錯選擇，因為在準備考試的過程中，將會學習到許多 K8s 的基本概念與操作，為後續較為進階的操作與應用打下穩固的基礎。

> 考證照是需要花錢報名考試的，但如果以「打基礎」的角度來看，並不一定要花錢去考照，重點是具備「能」考過 CKA 的基礎知識。

### 文章架構與規劃

在開始閱讀文章之前，以下三項技能建議先點起來：

* **Linux 基本操作能力**：cd、ls、chmod、grep、mkdir、tail、curl、systemctl、標準化輸出、管線等等的操作就不多提了，重點是熟悉 vim 的操作方式，例如游標移動、新增行數、回到上一步(undo)、存檔退出等等，因為之後會有許多時間在編輯 yaml，熟悉 vim 會方便許多。

* **了解最基本的容器概念**：至少要知道容器的基本概念，如果真的沒有概念，這裡提供三個步驟入門：
  1. 了解「為何需要容器？」
  2. 自己打包一個 image
  3. 將打包好的 image 變成容器跑起來。

  > 這裡提供一個相當不錯的影片教學：「[30 分鐘 Docker 入門教程](https://www.youtube.com/watch?v=Ozb9mZg7MVM)」。

* **網路的基本概念**：例如 IP、Port、DNS、路由規則等等，可以去網路上找一篇講網路概論的文章補齊，簡單了解就好。

### 章節規劃

> 標 `*` 的主題不在 CKA 考綱內。

1. **Basic concept**：

| 天數 | 主題|
| --- | --- |
| Day 02 |[Kubernetes 的架構與組件](CH1-to-6/01-Basic-Concept/Day%2002%20-【Basic%20Concept】：Kubernetes%20的架構與組件.md)
| Day 03 |[建立 Kubeadm Cluster +  Bonus Tips](CH1-to-6/01-Basic-Concept/Day%2003%20-【Basic%20Concept】：使用%20Kubeadm%20建立%20Kubernetes%20Cluster%20+%20相關的%20Bonus%20Tips.md)
| Day 04 |[Pod](CH1-to-6/01-Basic-Concept/Day%2004%20-【Basic%20Concept】：Pod.md)
| Day 05 |[Pod 中的環境變數與指令](CH1-to-6/01-Basic-Concept/Day%2005%20-【Basic%20Concept】：Pod%20中的環境變數與指令.md)
| Day 06 |[ReplicaSet、Deployment & StatefulSet](CH1-to-6/01-Basic-Concept/Day%2006%20-【Basic%20Concept】：ReplicaSet、Deployment%20&%20StatefulSet.md)
| Day 07 |[Rolling Update & Rollback](CH1-to-6/01-Basic-Concept/Day%2007%20-【Basic%20Concept】：Rolling%20Update%20&%20Rollback.md)
| Day 08 |[Namespace](CH1-to-6/01-Basic-Concept/Day%2008%20-【Basic%20Concept】：Namespace.md)
| Day 09 |[Service](CH1-to-6/01-Basic-Concept/Day%2009%20-【Basic%20Concept】：Service.md)
| Day 10 |[kubectl 基本指令彙整](CH1-to-6/01-Basic-Concept/Day%2010%20-【Basic%20Concept】：kubectl%20基本指令彙整.md)
| Day 11 |[專案的打包與部署 --- Helm](CH1-to-6/01-Basic-Concept/Day%2011%20-【Basic%20Concept】：Helm.md)

2. **Storage**：

| 天數 | 主題|
| --- | --- |
| Day 12 |[ConfigMap & Secret](CH1-to-6/02-Storage/Day%2012%20-【Storage】：ConfigMap%20&%20Secret.md)
| Day 13 |[Volume 的三種基本應用 --- emptyDir、hostPath、configMap & secret](CH1-to-6/02-Storage/Day%2013%20-【Storage】：Volume%20的三種基本應用%20---%20emptyDir、hostPath、configMap%20&%20secret.md)
| Day 14 |[PV、PVC & StorageClass](CH1-to-6/02-Storage/Day%2014%20-【Storage】：%20PV、PVC%20&%20StorageClass.md)


3. **Workloads & Scheduling**：

| 天數 | 主題|
| --- | --- |
| Day 15 |[Manual Scheduling(上)：nodeName & nodeSelector](CH1-to-6/03-Workloads-and-Scheduling/Day%2015%20-【Workloads%20&%20Scheduling】：Manual%20Scheduling(上)：nodeName%20&%20nodeSelector.md)
| Day 16 |[Manual Scheduling(下)：Affinity & Taint](CH1-to-6/03-Workloads-and-Scheduling/Day%2016%20-【Workloads%20&%20Scheduling】：Manual%20Scheduling(下)：Affinity%20&%20Taint.md)
| Day 17 |[Static Pod & DaemonSet](CH1-to-6/03-Workloads-and-Scheduling/Day%2017-【Workloads%20&%20Scheduling】：Static%20Pod%20&%20DaemonSet.md)
| Day 18 |[*進階部署策略：Blue-Green & Canary](CH1-to-6/03-Workloads-and-Scheduling/Day%2018-【Workloads%20&%20Scheduling】：進階部署策略：Blue%20Green%20&%20Canary.md)
| Day 19 |[資源管理 --- Pod QoS、LimitRange & ResourceQuota](CH1-to-6/03-Workloads-and-Scheduling/Day%2019-【Workloads%20&%20Scheduling】：資源管理%20---%20Pod%20QoS、LimitRange%20&%20ResourceQuota.md)

4. **Services & Networking**：

| 天數 | 主題|
| --- | --- |
| Day 20 |[Kubernetes 的網路基本架構](CH1-to-6/04-Services-and-Networking/Day%2020%20-【Services%20&%20Networking】：Kubernetes%20的網路基本架構.md)
| Day 21 |[TLS/SSL in Kubernetes](CH1-to-6/04-Services-and-Networking/Day%2021%20-【Services%20&%20Networking】：TLS%20in%20Kubernetes.md)
| Day 22 |[憑證管理與kubeconfig](CH1-to-6/04-Services-and-Networking/Day%2022%20-【Services%20&%20Networking】：憑證管理與kubeconfig.md)
| Day 23 |[Service 的路由 --- Ingress](CH1-to-6/04-Services-and-Networking/Day%2023%20-【Services%20&%20Networking】：Service%20的路由%20---%20Ingress.md)
| Day 24 |[網路連線的守門員 --- Network Policy](CH1-to-6/04-Services-and-Networking/Day%2024%20-【Services%20&%20Networking】：網路連線的守門員%20---%20Network%20Policy.md)

5. **Cluster Configuration**：

| 天數 | 主題|
| --- | --- |
| Day 25 |[Cluster upgrade](CH1-to-6/05-Cluster-Architecture-Installation-and-Configuration/Day%2025%20-%20【Cluster%20Configuration】：Cluster%20upgrade.md)
| Day 26 |[etcd 的備份與還原](CH1-to-6/05-Cluster-Architecture-Installation-and-Configuration/Day%2026%20-%20【Cluster%20Configuration】：etcd%20的備份與還原.md)
| Day 27 |[權限管理 (一)：RBAC](CH1-to-6/05-Cluster-Architecture-Installation-and-Configuration/Day%2027%20-%20【Cluster%20Configuration】：權限管理%20(一)：RBAC.md)
| Day 28 |[權限管理 (二)：Service Account](CH1-to-6/05-Cluster-Architecture-Installation-and-Configuration/Day%2028%20-%20【Cluster%20Configuration】：權限管理%20(二)：Service%20Account.md)
| Day 29 |[權限管理 (三)：Security Context](CH1-to-6/05-Cluster-Architecture-Installation-and-Configuration/Day%2029%20-%20【Cluster%20Configuration】：權限管理%20(三)：Security%20Context.md)

6. **Troubleshooting & Monitoring**：

| 天數 | 主題|
| --- | --- |
| Day 30 |[Pod 的生命週期與監控](CH1-to-6/06-Troubleshooting-and-Monitoring/Day%2030%20-【Monitoring】：Pod%20的命週期與監控.md)
| Day 31 |[Troubleshooting 小技巧](CH1-to-6/06-Troubleshooting-and-Monitoring/Day%2031%20-【Troubleshooting】：Troubleshooting%20小技巧.md)

在文章的內容方面，系列的章節雖然以 CKA 的考試領域來劃分，但仍會提及 CKA 考試範圍之外的概念與相關實作，盡可能的涵蓋 K8s 的基礎操作。

## CKA 簡介

目前 CNCF 比較重要的 K8s 相關認證有以下三張：

* CKA
* CKAD
* CKS

> CKA 主要針對 Kubernetes 的操作與管理能力進行考核，較偏向「管理」，CKAD 則偏向「開發」，而 CKS 偏向「資安」。

CKA 考試均為實作題，15~20 題不等，需要在兩小時內寫完，考試範圍有五大領域：

Domain | weight
-------|--------
Storage | 10%
Troubleshooting | 30%
Workloads & Scheduling | 15%
Cluster Architecture, Installation & Configuration | 25%
Services & Networking | 20%


> 五大領域下面還有更細的子領域，可參考 [CKA 官網](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/#)

### **重要提醒**：CKA 考綱改版

CKA 在 2025/2/18 [改版](https://training.linuxfoundation.org/certified-kubernetes-administrator-cka-program-changes/)。新的考試內容和筆者在 2024 年 8 月考的版本有些差異。以下用 CNCF 公布的考綱 PDF，比較 v1.30 和目前的 v1.37。

> 考綱 PDF 可以在 CNCF 的 [cncf/curriculum](https://github.com/cncf/curriculum) 下載。

五大領域與權重都沒有改變。以下項目是 v1.37 新增或擴大的：

| 領域 | v1.37 考綱原文 |
| --- | --- |
| Cluster Architecture, Installation & Configuration | Use Helm and Kustomize to install cluster components |
| Cluster Architecture, Installation & Configuration | Understand extension interfaces (CNI, CSI, CRI, etc.) |
| Cluster Architecture, Installation & Configuration | Understand CRDs, install and configure operators |
| Cluster Architecture, Installation & Configuration | Implement and configure a highly-available control plane |
| Workloads & Scheduling | Configure workload autoscaling |
| Workloads & Scheduling | Configure Pod admission and scheduling (limits, node affinity, etc.) |
| Services & Networking | Define and enforce Network Policies |
| Services & Networking | Use the Gateway API to manage Ingress traffic |
| Storage | Implement storage classes and dynamic volume provisioning |

v1.37 的考綱中，沒有「Implement etcd backup and restore」這一項。不過，考綱是能力的大綱，不是題目清單。所以 etcd 的備份與還原還是值得練熟。

> 改版後，有考生在 Reddit 上分享考試心得（[原文連結](https://www.reddit.com/r/CKAExam/comments/1jbi4iw/discussion_of_the_updated_feb_18th_2025_cka_exam/)）。討論中提到兩點：
>
> * 考試更注重故障排除的能力。
> * 考試中出現了準備時沒看過的操作，例如 dpkg。
>
> 這些是考生的回報，不是官方資訊。

關於 Helm 與 Kustomize，筆者已經更新在「[Kubernetes-note](https://github.com/michaelchen1225/Kubernetes-note)」中。筆者會把其他新增主題的筆記，陸續補在[附錄](./附錄)。

好消息是報名考試後的模擬考 Killer.sh 也更新了他們的考題，所以還是能拿模擬考的分數來衡量自己是否準備好了。

---

CKA 考試的及格分數為 66 分，筆者在 2024 年 8 月順利通過了考試：

> [我的 CKA 攻略](./附錄/CKA%20攻略：我是如何滿分一次通過的？.md)

**考試成績：**

![cka-score](./pic/readme/cka-score.png)

**證書：**

![cka-certificate](./pic/readme/cka-certificate.png)

### 今日小結

今天我們從雲原生談起，從容器、微服務談到了 Kubernetes，簡單介紹了 Kubernetes 的特色，其中最重要的特色就是「彈性」，從容器編排、插件、部署環境等等，我們都能自行選擇、規劃。

### 下一篇：[Kubernetes 的架構與組件](CH1-to-6/01-Basic-Concept/Day%2002%20-【Basic%20Concept】：Kubernetes%20的架構與組件.md)

---
**參考資料**

* [CNCF official website](https://www.cncf.io/)

* [CNCF Wikipedia](https://en.wikipedia.org/wiki/Cloud_Native_Computing_Foundation)

* [Kubernetes official website](https://kubernetes.io/)

* [Certified Kubernetes Administrator (CKA)](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

* [什麼是雲端原生？](https://aws.amazon.com/tw/what-is/cloud-native/)

* [【科技云原声】第1期-何谓云原生？如何走近云原生？](https://www.youtube.com/watch?v=LIxvSwCOazI)
