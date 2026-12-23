# 내적(Dot Product)과 코사인 유사도

<aside>
💡

두 벡터 $\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$의 정렬 정도와 임베딩 유사도를 측정.

</aside>

### 내적

- Dot Product
- 두 벡터의 대응 성분끼리 곱해 더한 값(Scala, 스칼라)
- ‘방향 정렬 정도 + 벡터 크기'를 함께 반영
- 트랜스포머 어텐션(Query·Key 내적)이나 밀집 레이어 연산에서 내적은 기본 빌딩 블록. 특히 임베딩 벡터를 미리 단위 길이($\Vert{}\mathbf{u}\Vert{} = 1$)로 정규화(L2 normalization)해 두면, **내적 계산만으로 코사인 유사도와 같은 역할**을 빠르게 수행할 수 있음.

$$
\mathbf{u} \cdot \mathbf{v} = \sum_{i=1}^{n} u_i v_i = \Vert{}\mathbf{u}\Vert{}\Vert{}\mathbf{v}\Vert{}\cos\theta
$$

(여기서 $\Vert{}\mathbf{u}\Vert{} = \sqrt{\sum_{i=1}^n u_i^2}$는 벡터 $\mathbf{u}$의 크기/L2 노름, $\theta$는 두 벡터 사이의 각도.)

### 코사인 유사도(Cosine Similarity)

- 내적을 두 벡터의 길이(Norm, 노름) 곱으로 나눈 값으로 두 벡터가 이루는 각도의 코사인($\cos\theta$)
- '길이를 배제한 순수 방향의 유사성’
- 단어 빈도 벡터로 긴 문서와 짧은 문서를 비교할 때, 긴 문서는 전체 단어가 많아 내적이 커질 수 있음. 코사인 유사도는 벡터 크기로 나누어 **문서 길이 차이를 없애고 주제/방향 유사성**을 비교하기 좋음

$$
\text{cosine\_similarity}(\mathbf{u}, \mathbf{v}) = \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\Vert{}\mathbf{u}\Vert{} \, \Vert{}\mathbf{v}\Vert{}}
$$

값의 범위는 $-1$ ~ $+1$(음수 성분이 없는 빈도/카운트 벡터 등에서는 보통 $0$ ~ $+1$ 사이).