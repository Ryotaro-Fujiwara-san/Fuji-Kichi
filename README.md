# 研究開発・起業をする上で心がけること

可能な限り新規性のある研究を目指す！

資金調達はK-NIC( https://www.k-nic.jp/program/12097/ )を参考にする！

将来的にはエストニア・ニューヨーク・ロサンゼルス・シドニーに事業を展開する！

# Kichi-Kichi

現場の人手不足に対し、従来の産業用、サービスロボットは導入コストとティーチング（プログラミング）の工数が高すぎて中小現場やサービス領域に普及していません。

熟練者の作業を三人称視点の映像と音声から学習し、自然言語や動画撮影によるフィードバックで技能を継続的に改善するとともに、異なるロボット間で再利用可能な形で蓄積・共有する、ロボット技能学習AIエージェント基盤の開発を目標にします。

実際にこの学習エンジンで見よう見まねで動くロボットに対して、自然言語とカメラにより時折ユーザーが動作にダメ出ししたり修正を加える微修正UIにより、特別な機器やプログラミング知識を用いずにファインチューニングをできるようにします。また撮影時にシステム側から「今、指先にどのくらい力を入れましたか？」「なぜその角度からアプローチしたのですか？」と音声で逆質問するインタラクティブ撮影機能を組み込むことで、学習データの質を劇的に高めます。
さらに、初めて扱う未知の物体に対しても、ロボットは自律的に学習して対応します。触覚センサー付きのハンドを使って物体を回転させながら多角的に形を捉え、さらに力を加えてどれくらい変形するかを観測することで、その物体の硬さを予測します。こうして得られた形状や硬さの情報は、仮想空間（シミュレータ）内に立体データとして再現し、保存します。
データが完成したら、仮想空間で大量のシミュレーション（強化学習）を行い、その物質を自在に扱える知識として保存します。まずLeRobot(またはそれに追加でAlohaMini2)で検証し、最終的には、Unitree R1 EDUまたはUnitree R1-A7-D Standardのような安価な機体が特別なファインチューニング作業を通さずに、特定のタスクをこなせることで導入コストを下げ、資金調達を実現します。また将来的には複数台の学習データを共有することで、タスクを自動的に増やします。さらにVLMやVLAを最新モデルにしても再学習することで使い回せるようにします。

まずロボティクス企業へのソフトライセンスで収益化し、その資金で安価なハードウェアを実質無料〜低価格でばら撒くことで現場データを独占的に収集し、AI精度をさらに高めるサイクルを作ります。

ハード設計はこれを参照：https://buildrobo.fun


# Gachi-Gachi
完全自動化できない非定型作業の現場で、『邪魔になる・調整が面倒』せいで定着しない既存スーツの欠陥をなくし、熟練者の“体を壊さない動き方”を未経験者にも違和感なく再現・定着させること。

姿勢センサーのみから人間の運動意図をリアルタイムに推定し、人間の身体状態・動作・作業負荷・運動意図をリアルタイムに理解し、作業者や環境に応じて最適な身体補助を実現し、AIによって動作を先読みして最適な補助力を自動制御する、介護・物流分野向け次世代パワードスーツ技術

# Gachi-Kichi
環境との相互作用を利用して、量子状態を生成・安定化する新しい量子制御システム、最終的には、このシステムで実証した制御原理を専用の量子制御回路や量子チップに実装


# Light-saber
https://youtu.be/qOAenK39gfs?si=6BnBq15Y5TOCuB49

収縮螺旋筒の中に硬い軸(硬い軸は多段伸縮（テレスコピック）)を入れ、バネで筒と内部で接続。 さらに筒内部にスピーカーを用意。また接触部分が発光するようにする。この時、　 RGB LEDテープライト(ALITOVE LEDテープライト WS2812B)をLEDライトシートを使用して光を均質に拡散させる。発光箇所はセンサー(薄膜圧力センサー (0~20kg)(DF9-40)は厚さ0.25mmの極薄フィルム形状で、螺旋筒とバネの接点や曲面に挟み込んで衝撃位置を検知できます。)で検知する。

## 気になる論文

1. [まず最初にやること・読む本](https://techbookfest.org/product/gYKKXa0gFGc57GG9fRURqB?productVariantID=v8Ze7earE3cC8DkbQsmdK2)


1. [次に読むこと(ロボット全般)](https://github.com/oscardvs/robot-learning-book)


1. [最後に読むこと(VLA)](https://huggingface.co/spaces/herooooooooo/vla-from-scratch#:~:text=4%20Teleoperation%20data%20and%20imitation%20learning.%20*,flow%20matching%20(flagship)%2015%20Mixed%2Dlayer%20KV%2Dcache%20attention.)

4. UniSkill
https://arxiv.org/abs/2505.08787


6. [言語修正](https://arxiv.org/pdf/2502.19417))

6. [論理（シンボル）× 少量のデータで長期タスクを解く](https://arxiv.org/html/2508.21501v1)


6.  [行動の前に「頭の中で先読み・探索」する推論型VLA](https://arxiv.org/abs/2509.22643)

6.  [言葉を介さず「物理的な思考（潜在空間）」で推論する最新VLA](https://arxiv.org/html/2610.17540v1)

6.  [複雑な論理制約の下で、未知の障害物を推論・整理して進む](https://arxiv.org/abs/2606.06877))

6. 3DFlowAction
https://arxiv.org/abs/2506.06199
7. HIL-SERL
https://arxiv.org/abs/2410.21845
8. Real2Sim2Real / Active Tactile Exploration
• PhysTwin (Real2Sim2Real for Deformable Objects): https://arxiv.org/abs/2506.17972
• Active Tactile Exploration (Tactile-Driven Real2Sim): https://arxiv.org/abs/2409.16287


10. [2503.00779] Phantom: Training Robots Without Robots Using Only Human Videos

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
   
6.  [量子強化学習(量子機械学習)](https://item.rakuten.co.jp/bookfan/bk-4910558322/?ultra_crid=bk-4910558322&scid=s_kwa_pla_unpaid_209183&srsltid=AY6E961RxW59Qn_2PMnXBF_9BPNBcV6HyOrsDQTWFrHd3vJ_anptJdsnpjI)



## 最優先でやるもの

全て英語でアウトプット

(Python 3 エンジニア認定データ分析試験,G検定,E資格)

①これをメインに最優先で終わらせる(2027/6ヶ月)
https://ai-academy.deepsquare.deloitte.jp/courses/ai-engineer-set/

②Python 3 エンジニア認定データ分析模擬試験
を受けて本番(いつでも受講可能)へ
https://study.prime-strategy.co.jp/study/py3an3/

③2027/3月にG検定模擬試験を受けて本番に挑戦
https://study-ai.com/generalist/


④2027/8月にE資格模擬試験を受けて本番に挑戦
[JDLA E資格 問題集｜全120問【2026年版・無料】ディープラーニングエンジニア試験対策 | サキトの花](https://sakitoo.com/jdla-e-shikaku-mondaishu/)



　
