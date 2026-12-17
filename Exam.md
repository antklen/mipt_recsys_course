
## Теоретический минимум

**Общие понятия**

- Представление данных: interaction log и user-item матрица
- Проблема разреженности данных
- Explicit и implicit feedback
- Long tail
- Popularity bias
- Cold start (холодный старт)
- Feedback loop
- Position bias

**Evaluation**

- Способы разбиения данных в классических рекомендациях
- Способы разбиения данных в sequential recommendations
- Основные метрики: NDCG, Recall, Coverage
- Offline vs online evaluation

**Классические модели**

- Самый простой бейзлайн - рекомендация популярных
- Идея user/item KNN подхода
- Принцип работы ALS
- Чем отличается BPR-MF от ALS?
- В чем отличие SLIM/EASE от ItemKNN?
- Архитектура MultVAE
- Идея content-based подхода
- Что такое гибридные модели?

**Two stage approach**

- Схема многостадийного пайплайна, причина его использования
- Какие задачи решаются на этапах candidate generation, ranking и reranking?
- Виды ранжирующих лоссов: pointwise, pairwise, listwise
- В чем проблема бустинга при ранжировании, чем может помочь нейросеть?
- Как категориальные и вещественные признаки подают в нейросеть?

**Двухбашенные модели**

- Архитектура и функция потерь
- Почему для retrieval полезны двухбашенные модели?
- Зачем нужно использовать negative sampling?
- Основные виды negative sampling
- Роль Approximate Nearest Neighbor Search

**Sequential recommendations**

- Задача next-item prediction
- Архитектуры и постановка задачи обучения для GRU4Rec, SASRec, BERT4Rec
- Основная функция потерь для этих моделей

**Генеративные рекомендации**

- В чем заключается основная идея генеративного подхода к рекомендациям?
- Что такое Semantic IDs и как они получаются из эмбеддингов айтемов?
- Какие преимущества и недостатки у использования Semantic IDs по сравнению с обычными  item IDs?

**Графы, Cross-domain, RL**
- Представление данных взаимодействий в виде графа
- Идея message passing
- LightGCN и его отличие от GCN
- Как расширить MF на кросс-доменные рекомендации?
- Рекомендации как RL-задача: агент, среда, награда
- Дилемма exploration vs exploitation
- Многорукие бандиты





## Билеты


*Билет №1*

Этапы подготовки данных в рекомендательных задачах. Фильтрация, кодирование пользователей и айтемов. Способы разбиения данных в классических и sequential рекомендациях. Проблема data leakage.

*Билет №2*

Offline и online оценка рекомендательных систем. Метрики точности: Precision, Recall, HitRate, MRR, MAP, NDCG. Метрики помимо точности: coverage, diversity, novelty. Простые бейзлайны: Random, Most Popular, KNN (user-based и item-based).

*Билет №3*

Идея латентных факторов. SVD и его ограничения для рекомендаций. Funk SVD: постановка, функция потерь, обучение через SGD. Implicit feedback. iALS: confidence, функция потерь, Alternating Least Squares. Pairwise подход: BPR, negative sampling.

*Билет №4*

Линейные и нелинейные автоэнкодеры. SLIM и EASE: постановка, ограничения, отличия. MultVAE: архитектура и обучение, KL-annealing.

*Билет №5*

Content-based подход: идея, плюсы и минусы. Гибридные модели: схемы гибридизации. Factorization Machines и LightFM.

*Билет №6*

Двухстадийный подход. Разбиение данных. Генерация кандидатов: источники кандидатов и их объединение. Feature engineering, виды признаков для ранжирующей модели.

*Билет №7*

Двухстадийный подход. Ранжирующая модель. Выбор таргетов для модели ранжирования. Ранжирующие функции потерь: pontwise, pairwise, listwise losses, LambdaRank. Re-ranking: способы повышения разнообразия выдачи.

*Билет №8*

Two-tower approach. Мотивация и архитектура подхода. Способы построения item tower, user tower. Преимущества и недостатки двухбашенного подхода.

*Билет №9*

Two-tower approach. Обучение двухбашенных моделей. Функция потерь, similarity function, температура. Виды negative sampling. Sampling bias и logQ correction.

*Билет №10*

Нейросети против GBDT в ранжировании. Обработка категориальных признаков: embeddings, hashing trick, коллизии. Обработка вещественных признаков: log1p, квантильная трансформация, PLE.

*Билет №11*

Архитектуры взаимодействия признаков при ранжировании: Wide & Deep, DeepFM, DLRM, DCN-v2. Position bias, knowledge distillation.

*Билет №12*

Sequential recommendations. Next-item prediction. Стандартные бейзлайны - GRU4Rec, SASRec и BERT4Rec. Обучение и функции потерь, negative sampling.

*Билет №13*

Sequential recommendations. Варианты использования на стадиях retrieval и ranking. Учет дополнительных признаков и контентной информации, разного вида событий. Beyond next-item prediction - альтерантивные постановки. Примеры: PinnerFormer, ARGUS.

*Билет №14*

Генеративные рекомендации. Мотивация, идея подхода. Архитектуры: TIGER и decoder-only. Обучение генеративной модели. Генерация на инференсе, beam search, constrained decoding. Плюсы и минусы генеративных рекомендаций.

*Билет №15*

Semantic IDs. Основные способы построения. Residual quantization: RQ-KMeans, RQ-VAE. Проблема коллизий. Мультимодальность, добавление коллаборативного сигнала.

*Билет №16*

Графовое представление данных. GCN, LightGCN. Масштабирование: GraphSAGE. Упрощённые методы: UltraGCN.

*Билет №17*

Cross-domain рекомендации: постановка задачи. Подходы: CDIMF, UltraGCDR. Cross-domain sequential рекомендации: FLADRec, vertical federated learning.

*Билет №18*

Рекомендации как RL-задача. Exploration vs exploitation. Бандиты: ε-greedy, UCB, Thompson sampling, LinUCB.