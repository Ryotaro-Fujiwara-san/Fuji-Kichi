# 研究開発・起業をする上で心がけること

可能な限り新規性のある研究を目指す！

Inner Sky Labs株式会社を参考にする！

資金調達はK-NIC( https://www.k-nic.jp/program/12097/ )やIPA(https://www.ipa.go.jp/jinzai/mitou/advanced/2027first/rqr7mi000000i5zg-att/koubo20261215.pdf)を参考にする！

将来的にはエストニア・ニューヨーク・ロサンゼルス・シドニーに事業を展開する！

# Mini-Kichi
バスケットボールサイズの球体型ロボット(バスケットボール（直径約24cm）そのものを「左の半球・中央のリング・右の半球」の3つに分け、左右の半球自体を巨大な車輪として回転させる構造)に、一本ロボットアームが中央に格納されたロボット。ユーザーのスマホとBluetooth／テザリングで接続します。クラウドAIがスマホ経由で『右奥の黄色いテニスボールを取って戻ってこい』と司令を出し、実際の追いかけとキャッチは本体の安価なマイコンが反射神経でこなす形式にします。跳ね上げ（スイングアップ）式アームにカメラを付け、メインアームのカメラとは別に必要に応じて高い箇所から遠くを見渡せるようにします。
キャッチボールや会話によるティーチング(ユーザー自身が遊び方を発明(片付けや子供・ペットの遊び相手))ができる。
また球技(例えばキャッチボールや卓球、テニス、ゴルフなど)で飛んでいった球を回収する。(大きすぎるボールはアームが突いて持ってきてくれる)
基盤AIはKichi-Kichiを転用し、実証実験はlekiwiを使用する。
どのボールをどう取るか、誰に渡すかは現場でティーチングしてもらい、台数が増えるたびにデータが共有される。
また最新のソフトに随時更新されるようにする。

# Kichi-Kichi

熟練者の作業をロボットに搭載された三人称視点の映像と音声から学習し、自然言語や動画撮影によるフィードバックで技能を継続的に改善するとともに、異なるロボット間で再利用可能な形で継続学習・蓄積・共有する、ロボット技能学習AIエージェント基盤の開発を目標にします。(基盤AIエンジンは後述のGachi-Kichiを発展させる)

実際にこの学習エンジンで見よう見まねで動くロボットに対して、自然言語とカメラにより時折ユーザーが動作にダメ出ししたり修正を加える微修正UIにより、特別な機器やプログラミング知識を用いずにファインチューニングをできるようにします。また撮影時にシステム側から「今、指先にどのくらい力を入れましたか？」「なぜその角度からアプローチしたのですか？」と音声で逆質問するインタラクティブ撮影機能を組み込むことで、学習データの質を劇的に高めます。
また将来的には複数台の学習データを共有することで、タスクを自動的に増やします。さらにVLMやVLAを最新モデルにしても再学習することで使い回せるようにします。

# Gachi-Kichi
ニューロシンボリックAIに量子機械学習・量子認知科学のアプローチを適用できないかを模索します。

# Light-saber
https://youtu.be/qOAenK39gfs?si=6BnBq15Y5TOCuB49

収縮螺旋筒の中に硬い軸(硬い軸は多段伸縮（テレスコピック）)を入れ、バネで筒と内部で接続。 さらに筒内部にスピーカーを用意。また接触部分が発光するようにする。この時、　 RGB LEDテープライト(ALITOVE LEDテープライト WS2812B)をLEDライトシートを使用して光を均質に拡散させる。発光箇所はセンサー(薄膜イナストマーは厚さで、螺旋筒とバネの接点や曲面に挟み込んで衝撃位置を検知できます。)で検知する。

## 気になる論文

ここから↓はMini-kichi

1. [球体型ロボットプロトタイプ](https://www.itmedia.co.jp/aiplus/article/2511/13/1251113101/)

1.  [回路設計付無料3Dプリントソフト](https://www.tinkercad.com)

1.  [より高度な3Dプリントソフト](https://cad-kenkyujo.com/onshape/)

ここから↓はKichi-kichi

1. [まず最初にやること・読む本](https://techbookfest.org/product/gYKKXa0gFGc57GG9fRURqB?productVariantID=v8Ze7earE3cC8DkbQsmdK2)


1. [次に読むこと(ロボット全般)](https://github.com/oscardvs/robot-learning-book)


1. [最後に読むこと(VLA)](https://huggingface.co/spaces/herooooooooo/vla-from-scratch#:~:text=4%20Teleoperation%20data%20and%20imitation%20learning.%20*,flow%20matching%20(flagship)%2015%20Mixed%2Dlayer%20KV%2Dcache%20attention.)

6. [UniSkill(行動を見て学習)](https://arxiv.org/abs/2505.08787)

   
6. [言語修正](https://arxiv.org/pdf/2502.19417)

6.  [推論時に「重み」自体を動的に更新するアプローチ（Test-Time Training）](https://arxiv.org/abs/2604.06169)

6.  [継続学習](https://arxiv.org/pdf/2606.03979)


ここから↓はGachi-kichi

1. [ニューロシンボリック AIの全体像](https://neurosymbolic-ai-journal.com/system/files/nai-paper-981_0.pdf)


6. [ニューロシンボリックAIによる説明性が高い機械学習](https://community.ibm.com/community/user/japan/blogs/provision-ibm1/2024/02/27/vol99-0014-ai)


6. [ニューロシンボリックAIチュートリアル](https://github.com/neurosymbolic-learning/Neurosymbolic_Tutorial)


6. [ニューロシンボリックAIのロボット転用](https://arxiv.org/pdf/2612.00082)


6.  [量子強化学習(量子機械学習)](https://item.rakuten.co.jp/bookfan/bk-4910558322/?ultra_crid=bk-4910558322&scid=s_kwa_pla_unpaid_209183&srsltid=AY6E961RxW59Qn_2PMnXBF_9BPNBcV6HyOrsDQTWFrHd3vJ_anptJdsnpjI)


6.  [量子認知科学](https://www.psyarxiv.org/preprint/npebt/v1.pdf)


 ここから↓はライトセーバー
 
1.  [ライトセーバーの基本](https://3dnchu.com/archives/retractable-lightsaber-v4/)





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



　
