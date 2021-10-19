# 神經架構搜尋 (Neural Architecture Search, NAS) 簡介

神經網路的研究從 Frank Rosenblatt 在 1957 年發明的《單層感知器》開始萌芽 \cite{Rosenblatt1958ThePA} ，到了 Hinton 等人在 1986 年 \cite{Rumelhart1986LearningRB} 重新發明反傳遞演算法，並成功應用在語音辨識等問題之後，有過一陣研究熱潮。

熱潮退去後，仍有些研究者持續改良神經網路模型，像是 LeCun \cite{LeCun1998GradientbasedLA} 等人所提出的卷積神經網路，在影像識別領域就有優異的表現。

2011 年繪圖處理器硬體上的進展，以及 ImageNet 等大量測試集的出現，引發了神經網路的新一波研究發展，很多論文改良了卷積神經網路的架構，讓神經網路的層數加深並在許多領域表現優異，這些新發產被統稱為《深度學習技術》 \cite{Szegedy2015GoingDW} \cite{Ioffe2015BatchNA} \cite{Chollet2017XceptionDL} 。

然而這些神經網路架構，通常是由創造者的知識經驗所設計出來的。

於是我們不禁想問，既然神經網路可以建構出《影像辨識、語音辨識、語言生成》等模型，那麼我們能否用程式自動建構出神經網路呢？
