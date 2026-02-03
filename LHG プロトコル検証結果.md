
本報告書は、LHG（Liquid-to-Holographic Graph）プロトコルの理論設計に対し、Pythonシミュレーションによる定量的検証を行い、その工学的実現性と限界値を確定させたものである。

---

## Phase 1: 理論モデルの定量化 (Quantification of Logic)

### 1.1 Isometry Gap と「コストの壁」の特定

**【原本の理論: Sec 5.3 近似埋め込みと構造緩和】**

LHGは、物理ノード配置のランダム性を克服するため、厳密なHaPPY符号（Perfect Tensor）ではなく、構造的欠陥（Isometry Gap $\epsilon$）を持つ「歪んだ五角形」を許容する。

しかし、$\epsilon$ の拡大は、蒸留コスト $n_{dist}$ の対数的な爆発（Cost Wall）を招くことが理論的に予測されていた。

$$n_{dist}(\epsilon) \approx \log_{\frac{3}{2}} \left( \frac{1 - F_0}{1 - (F_{ideal} + \chi \epsilon)} \right)$$

この式において、分母 $1 - (F_{ideal} + \chi \epsilon) \to 0$ となる点近傍でコストは発散する。

**【検証結果: Cost Wall Simulation】**
シミュレーションにより、$\epsilon$ を $0.0$ から増加させた際の蒸留回数の推移を解析した。

![[cost_wall_analysis.png]]

- **観測事実:** 初期フィデリティ $F_0$ ($0.85 \sim 0.92$) の値に関わらず、**$\epsilon \approx 0.051$** を超えた地点で、蒸留回数が経済的限界（例: 20回以上）を突破し、事実上の垂直な壁（Singularity）が出現した。
    
- **物理的解釈:** これは、HaPPY符号の誤り訂正能力を維持するために必要な物理リンクの品質要求が、$\epsilon > 0.05$ では $1.0$（物理的に不可能）に近づくためである。
    

**【確定仕様】**

- **最大許容構造緩和 ($\epsilon_{max}$): 0.05 (5%)**
    
    L3コントローラは、埋め込み探索時のコスト関数において、$\epsilon > 0.05$ となるトポロジー候補を即時棄却（Pruning）する。
    

---

### 1.2 制御ホライズンと Cleaning Lemma の限界

**【原本の理論: Sec 8.2 実時間での再定義条件】**

Cleaning Lemma によるホログラフィックな自己修復が機能するためには、再構成指令が量子メモリの寿命 $T_2$ 内に届く必要がある。

$$2\cdot \frac{\mathrm{dist}(A,B)}{c} + t_{\mathrm{compute}} < T_2$$

また、Sec 8.3 では、この条件を満たさない遠距離通信において、大域制御（Global）から局所制御（Local）へフォールバックした際の「準最適化ペナルティ $\kappa$」を以下のように定義した。

$$Cost_{local} \approx \kappa \cdot Cost_{global} \quad (\kappa > 1)$$

**【検証結果: Horizon Simulation】**
$T_2 = 2.0 \text{ ms}$（適度なメモリ性能）を想定し、通信距離に対する経路形成成功率を測定した。

![[horizon_analysis.png]]

- **The Cliff (Globalの限界):** 距離 **110 km** までは成功率 100% であったが、**120 km** で 48%、**130 km** で 0% に急落した。これは $RTT \approx 2 \text{ ms}$ となる物理的限界と一致する。
    
- **Localのロバスト性:** Local Greedy（自律制御）は距離に関わらず成功率 100% を維持した。
    
- **ペナルティ $\kappa$ の値:** 驚くべきことに、Local制御時のコスト増分 $\kappa$ は **1.00 〜 1.05** の範囲に収束した。これは、高密度なLHGネットワークが双曲幾何学的性質（Gromov $\delta$-hyperbolic）を持ち、Greedyパスが測地線に近い効率を持つという理論予測 を裏付けるものである。
    

**【確定仕様】**

- **動的制御ホライズン ($D_{crit}$): 110 km**
    
    通信距離が 110 km を超える場合、SDNによる大域最適化を放棄し、自律的なGreedyルーティングへ切り替える。
    

---

## Phase 2: 混雑制御と在庫動力学 (Congestion Control)

### 2.1 在庫のリアプノフ安定性と崩壊回避

**【原本の理論: Sec 9.1 在庫動力学 & Sec 11.3 アドミッション制御】**

ネットワーク全体のエンタングルメント密度 $\rho(t)$ の時間発展は、生成 $\Lambda$ と消費 $\Gamma$ のバランスで決まる。

$$\dot \rho(t) = \Lambda(t) - \Gamma(t)$$

Sec 10.3 では、 $\rho$ が臨界値を下回った際にトポロジーが崩壊する「相転移的崩壊 (Congestion Collapse)」のリスクが指摘されていた。

**【検証結果: Burst Simulation】**
10倍のトラフィックバースト（Flash Crowd）を印加するストレステストを実施した。

![[burst_analysis.png]]

- **No Control (無策):** バースト開始直後に $\rho \to 0$ へと垂直落下し、スループットが低迷する「死の螺旋」が観測された。負荷終了後も回復に長時間を要した。
    
- **LHG Admission Control (制御あり):** $\rho_{crit} = 0.40$ を閾値として低優先度要求を遮断（Shedding）するロジックを実装。
    
    - 結果、在庫は $\rho = 0.40$ でクランプされ、完全枯渇を回避した。
        
    - 負荷終了時には、温存された在庫により即座に定常状態 ($\rho_{target}=0.8$) へV字回復した。
        

**【確定仕様】**

- **目標在庫密度 ($\rho_{target}$): 0.80**
    
- **危険閾値 ($\rho_{crit}$): 0.40**
    
    $\rho < 0.40$ の領域では「Emergency Mode」として動作し、ネットワーク自身の生存（回復能力）を最優先する。
    

---

## Phase 3: 物理層のリアリズム (Physical Realism)

### 3.1 異種デバイス接続の「悲劇」

**【原本の理論: Sec 4.4 量子ハードウェア抽象化 (Q-HAL)】**

![[device_decay.png]]

Q-HALは物理デバイスの差異を隠蔽するが、物理的な時間スケールの不一致までは解消できない。

特に、以下の $T_2$ 制約が異種間リンクでボトルネックとなることが懸念された。

$$t_{\mathrm{op\_slow}} \ll T_{2\_\mathrm{fast}}$$

すなわち、「遅いデバイス」の操作を待つ間に、「速いデバイス」の寿命が尽きる問題である。

**【検証結果: Heterogeneous Link Simulation】**
以下の3パターンの接続シミュレーションを実施した。

1. **Superconducting $\leftrightarrow$ Superconducting:** 成功 ($F \approx 0.99$)。両者とも $T_2$ は短いが、操作がナノ秒単位で終わるため問題なし。
    
2. **NV Center $\leftrightarrow$ NV Center:** 成功 ($F \approx 0.98$)。操作は遅いが、両者とも $T_2$ が秒単位であるため問題なし。
    
3. **Superconducting $\leftrightarrow$ NV Center (異種接続):** **失敗 (FAIL)**。
    
    - **結果:** リンクフィデリティ $F \approx 0.52$（蒸留不可能）。
        
    - **原因:** NV側の操作（$10 \sim 100 \mu s$）を完了する頃には、超伝導側の量子状態（$T_2 \approx 100 \mu s$）がデコヒーレンスによりほぼランダムな状態へ崩壊していた。
        
![[hetero_link_analysis.png]]

**【確定仕様】**

- **異種直接接続の禁止 (Architecture Constraint):**
    
    プロトコルレベルで、特性の異なるデバイス間の直接エンタングルメント生成を禁止する。
    
    異種デバイスを接続する場合は、必ず中間に**「バッファリング能力を持つ中継ノード（Broker Node）」**を配置し、スワップ操作のタイミングを調整するアーキテクチャを採用する。

---

### **最終結論**

以上のPhase 1〜3の検証により、LHGプロトコルは以下のパラメータセットにおいて、理論的に整合し、かつ工学的にロバストに動作することが証明された。

| **パラメータ**              | **記号**           | **確定値**       | **根拠となる理論 (lhg-0.md)**      |
| ---------------------- | ---------------- | ------------- | --------------------------- |
| **Isometry Gap**       | $\epsilon_{max}$ | **0.05**      | Sec 5.3 構造緩和コストモデル          |
| **Control Horizon**    | $D_{crit}$       | **110 km**    | Sec 8.2 Cleaning Lemma 遅延制約 |
| **Optimality Penalty** | $\kappa$         | **< 1.05**    | Sec 8.3 準最適化ペナルティ           |
| **Critical Density**   | $\rho_{crit}$    | **0.40**      | Sec 9.2 リアプノフ安定性            |
| **Hetero-Policy**      | -                | **No Direct** | Sec 4.4 Q-HAL 抽象化限界         |
