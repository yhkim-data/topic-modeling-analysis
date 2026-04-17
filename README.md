# 애도연구 동향분석: LDA 토픽모델링 + 키워드 네트워크

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![LDA](https://img.shields.io/badge/LDA-Topic%20Modeling-green)
![NetworkX](https://img.shields.io/badge/NetworkX-Keyword%20Network-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

국내 애도(bereavement) 연구 논문 (2015-2024) 의 주제어를 **LDA 토픽모델링**과 **키워드 동시출현 네트워크 분석**으로 연구 동향을 파악한 프로젝트입니다.

## 분석 개요

- **데이터**: KCI 등재 애도연구 논문의 주제어 (keyword)
- **분석 기간**: 2015~2024년 (10년)
- **분석 단위**: 논문별 주제어 리스트

## 분석 방법론

### 1. 키워드 네트워크 분석
- 동의어 통합 (예: "배우자 사별" → "배우자사별")
- **동시출현(Co-occurrence) 네트워크** 구축
- 중심성 분석: 연결중심성, 매개중심성, 근접중심성
- **PyVis 인터랙티브 네트워크** 시각화

### 2. LDA 토픽모델링
- Gensim LDA (alpha/eta auto)
- **Coherence Score (c_v)** 기반 최적 토픽 수 자동 탐색 (k=4~12)
- 토픽별 키워드 가중치 시각화

### 3. 시기별 비교 분석
- 1기 (2015-2019) vs 2기 (2020-2024) 키워드 변화
- 연도별 논문 수 추이
- 연구분야별 분포 (심리학적/사회문화적/임상/사회복지)

### 4. 추가 분석
- 4단계 시기 구분별 토픽 트렌드
- 토픽 클러스터 네트워크 시각화

## 결과물

```
output/
├── network.html              # 인터랙티브 키워드 네트워크 (PyVis)
├── centrality.png            # 중심성 분석 차트 (연결/매개/근접)
├── centrality_results.xlsx   # 중심성 수치 테이블
├── wordcloud.png             # 키워드 워드클라우드
├── lda_topics.png            # LDA 토픽별 키워드
├── coherence.png             # Coherence Score 그래프
├── period_comparison.png     # 시기별 핵심 키워드 비교
├── year_trend.png            # 연도별 논문 수 추이
├── research_field.png        # 연구분야별 분포
└── field_year_heatmap.png    # 연도×연구분야 히트맵
```

## 폴더 구조

```
├── Bereavement analysis .ipynb   # 메인 분석 (LDA + 네트워크 + 시각화)
├── additional/
│   └── additional.ipynb          # 추가 분석 (시기별 트렌드, 클러스터 네트워크)
├── output/                       # 시각화 결과 (PNG + HTML + XLSX)
└── lib/                          # PyVis 네트워크 JS 라이브러리
```

## 실행 방법

```bash
pip install pandas numpy gensim networkx pyvis wordcloud matplotlib openpyxl
```

```python
# Jupyter Notebook에서 실행
# Bereavement analysis .ipynb → 메인 분석
# additional/additional.ipynb → 추가 분석
```

## 사용 기술

| 분류 | 기술 |
|------|------|
| 언어 | Python 3.8+ |
| 토픽모델링 | Gensim (LDA, CoherenceModel) |
| 네트워크 분석 | NetworkX, PyVis |
| 시각화 | Matplotlib, WordCloud |
| 데이터 처리 | Pandas, NumPy |
