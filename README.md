# Kichi-Kichi

現場の人手不足に対し、従来の産業用、サービスロボットは導入コストとティーチング（プログラミング）の工数が高すぎて中小現場やサービス領域に普及していません。

## 開発目標（MVP） / Development goals (MVP)



熟練者の作業を三人称視点の映像と音声から学習し、自然言語によるフィードバックで技能を継続的に改善するとともに、異なるロボット間で再利用可能な形で蓄積・共有する、ロボット技能学習AIエージェント基盤の開発を目標にします。

実際にこの学習エンジンで見よう見まねで動くロボットに対して、自然言語とカメラにより時折ユーザーが動作にダメ出ししたり修正を加える微修正UIにより、特別な機器やプログラミング知識を用いずにファインチューニングをできるようにします。また撮影時にシステム側から「今、指先にどのくらい力を入れましたか？」「なぜその角度からアプローチしたのですか？」と音声で逆質問するインタラクティブ撮影機能を組み込むことで、学習データの質を劇的に高めます。
さらに、初めて扱う未知の物体に対しても、ロボットは自律的に学習して対応します。触覚センサー付きのハンドを使って物体を回転させながら多角的に形を捉え、さらに力を加えてどれくらい変形するかを観測することで、その物体の硬さを予測します。こうして得られた形状や硬さの情報は、仮想空間（シミュレータ）内に立体データとして再現し、保存します。
データが完成したら、仮想空間で大量のシミュレーション（強化学習）を行い、その物質を自在に扱える知識として保存します。まずLeRobot(またはそれに追加でAlohaMini2)で検証し、最終的には、Unitree R1 EDUまたはUnitree R1-A7-D Standardのような安価な機体が特別なファインチューニング作業を通さずに、特定のタスクをこなせることで導入コストを下げ、資金調達を実現します。また将来的には複数台の学習データを共有することで、タスクを自動的に増やします。さらにVLMやVLAを最新モデルにしても再学習することで使い回せるようにします。

まずロボティクス企業へのソフトライセンスで収益化し、その資金で安価なハードウェアを実質無料〜低価格でばら撒くことで現場データを独占的に収集し、AI精度をさらに高めるサイクルを作ります。

ハード設計はこれを参照：https://buildrobo.fun

資金調達はK-NIC( https://www.k-nic.jp/program/12097/ )を参考にする

## 気になる論文
1. Diffusion Policy
https://arxiv.org/abs/2303.04137

2. https://arxiv.org/pdf/2509.25373

3. \pi_0 (Pi-Zero) 〜最新バージョンまで
https://arxiv.org/abs/2410.24164
4. UniSkill
https://arxiv.org/abs/2505.08787
5. 3DFlowAction
https://arxiv.org/abs/2506.06199
6. HIL-SERL
https://arxiv.org/abs/2410.21845
7. Real2Sim2Real / Active Tactile Exploration
• PhysTwin (Real2Sim2Real for Deformable Objects): https://arxiv.org/abs/2506.17972
• Active Tactile Exploration (Tactile-Driven Real2Sim): https://arxiv.org/abs/2409.16287

8. https://arxiv.org/pdf/2502.19417

9. [2503.00779] Phantom: Training Robots Without Robots Using Only Human Videos

1. Sleep
https://arxiv.org/pdf/2606.03979
2. TTT (Test-Time Training)
[https://arxiv.org/abs/2407.04620](https://arxiv.org/pdf/2604.06169)

4. TRM (Tiny Recursion Model)
https://github.com/SamsungSAILMontreal/TinyRecursiveModels
5. CTM (Continuous Thought Machine)
https://github.com/SakanaAI/continuous-thought-machines
6. MambaInLlama
https://arxiv.org/abs/2408.15237

5.  https://www.alphaxiv.org/ja/abs/2611.32654

6.  [世界モデル](https://arxiv.org/pdf/2603.19312)
   
6.  [量子強化学習][https://sites.google.com/view/qstbrainmind/研究業績/論文-等/論文等2021年#h.4me6q0m7u088](https://research.smeai.org/quantum-reinforcement-learning-semantic-extension-symbol-grounding/)


## 最優先でやるもの

全て英語でアウトプット

(Python 3 エンジニア認定データ分析試験,G検定,E資格,R検定)

①これをメインに最優先で終わらせる(2027/6ヶ月)
https://ai-academy.deepsquare.deloitte.jp/courses/ai-engineer-set/

②Python 3 エンジニア認定データ分析模擬試験
を受けて本番(いつでも受講可能)へ
https://study.prime-strategy.co.jp/study/py3an3/

③2027/3月にG検定模擬試験を受けて本番に挑戦
https://study-ai.com/generalist/


④2027/8月にE資格模擬試験を受けて本番に挑戦
[JDLA E資格 問題集｜全120問【2026年版・無料】ディープラーニングエンジニア試験対策 | サキトの花](https://sakitoo.com/jdla-e-shikaku-mondaishu/)

隙間時間にR検定(ロボットスペシャリスト C1) (いつでも受講可能/自学習)
https://robotmate-hub.com/r-certification/


　
