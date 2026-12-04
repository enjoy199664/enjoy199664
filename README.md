## 소개

- 성명: 배현종
- 대학: Monash University (Australia), Mathematical Statistics 전공
- 연락처: enjoy199664@gmail.com
- 사용 도구
  1. Python (+ MLflow, Docker)
  2. R
  3. Tableau
  4. SQL: BigQuery, PostgreSQL, Oracle (자격증 공부용)
  5. SPSS (자격증 공부용)
  6. GitHub Actions (자동화)
- 자격증
  1. TOEIC 920
  2. SQLD (SQL 개발자)
  3. 컴퓨터활용능력 2급
  4. ADsP (데이터분석 준전문가)
  5. 사회조사분석사 2급
  6. 한국사 1급 
- 사용 AI: Claude Sonnet 5.5


## 포트폴리오 리스트 (**최신 순**) 

> 각 저장소의 구성(폴더 구조, 코드 위치 등)과 작성 배경은 아래 [참고사항](#참고사항)에 정리해 두었습니다. 확인 후 보시면 이해가 빠릅니다.

### DACON 온라인 대회 (2026-11)

- 한국언론진흥재단 《신문과방송》 독자 데이터를 분석해, 콘텐츠 기획과 서비스 개선에 참고할 수 있는 발견형 인사이트(데이터에서 확인되는 사실과 패턴)를 도출 (**Python**) (github: https://github.com/enjoy199664/Dacon_Korea_Press_Foundation, 데이터: https://dacon.io/competitions/official/236606/data) ([사용 기법 및 이론 정리](stats_ml_methods/25_dacon_newspaper_broadcast.md)) 

- (FastAPI 체험 가능) 스마트 물류창고 출고 지연 예측 모델 구축 (github: https://github.com/enjoy199664/dacon_warehouse, 데이터: https://dacon.io/competitions/official/236696/data) (**Python**) ([사용 기법 및 이론 정리](stats_ml_methods/24_dacon_warehouse.md)) ([Docker API 체험 링크, 체험 예시 데이터는 README 확인](https://dacon-warehouse.onrender.com/docs))


### 자동화 실습 (GitHub Actions) (2026-10 ~ 2026-11)

- 주문(결제·배송) 데이터를 기반으로 군집을 분류하는 군집 모델의 예측 자동화 파이프라인을 구성 (**sql, python**) (github: https://github.com/enjoy199664/cluster_auto_pipeline, kaggle: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

- 기상청 ASOS 기온 이상치 분류 모델과 모델 예측 자동화 파이프라인 설계 (모델 학습 설계에 한계가 있음, README 참고) (**python**) (github: https://github.com/enjoy199664/outlier_predict_auto_pipeline, 데이터: 공공데이터 포털 https://www.data.go.kr/data/15057210/openapi.do) ([사용 기법 및 이론 정리](stats_ml_methods/21_kma_api.md))


### 2026-09 ~ 2026-11

- (FastAPI 체험 가능) 한국전력거래소의 시간별 전국 전력수요량(2022~2025)으로 예측 모델을 구현 (**python**) (github: https://github.com/enjoy199664/Hourly_power_demand, 데이터: https://www.data.go.kr/data/15065266/fileData.do) ([Docker API 체험 링크, 체험 예시 데이터는 README 확인](https://hourly-power-demand.onrender.com/docs))

- discount (할인)이나 BOGO(buy-one-get-one, 하나 사면 하나 더) 오퍼를 제공했을 때, 30일이라는 단기간 동안 오퍼가 1인당 결제 금액을 실제로 늘리는지 확인 + 나이, 소득 구간, 성별에 따라 이 오퍼 효과에 차이가 있는지 이질적 처치 효과도 별도 확인 (**sql, python**) (github: https://github.com/enjoy199664/Starbucks, 데이터: 스타벅스 실습 데이터 https://github.com/eugeniftimoaie/starbucks-promotion-strategy/tree/main/data) ([사용 기법 및 이론 정리](stats_ml_methods/18_starbucks.md))

- 매장 평균 평점이 0.5 단위로 반올림되어 표시될 때, 실제보다 높게 반올림된 평점이 방문객 증가로 이어지는지를 불연속 회귀(RD)로 검증 (**sql, R**) (github: https://github.com/enjoy199664/yelp_RD, kaggle: https://www.kaggle.com/datasets/yelp-dataset/yelp-dataset) ([사용 기법 및 이론 정리](stats_ml_methods/17_yelp_rd.md))

- (Tableau 대시보드) 한국은행 ECOS 거시지표들에 대해 지표별 ARIMA와 VAR의 예측 성능을 MAE·RMSE로 비교 + 그레인저 인과성 검정과 충격반응IRF 그래프로 지표 간 관계를 해석 (**sql, python**) (github: https://github.com/enjoy199664/ECOS_KOREA, 데이터: 한국은행 경제통계시스템 ECOS Open API https://ecos.bok.or.kr/api/) ([사용 기법 및 이론 정리](stats_ml_methods/16_ecos.md))

- Microsoft Azure 서버 장비에서 부품 결함이 발생하기까지 걸리는 시간에 어떤 변수가 영향을 주는지 확인 + 기계 모델마다 시간이 지남에 따라 결함이 발생하는 양상이 다른지 추가 검증 (**sql, python**) (github: https://github.com/enjoy199664/microsoft_azure, kaggle: https://www.kaggle.com/datasets/arnabbiswas1/microsoft-azure-predictive-maintenance) ([사용 기법 및 이론 정리](stats_ml_methods/15_microsoft_azure.md))

- 경쟁사 등장에 따른 매출 저하가 유의미하게 관찰되는지 인과분석(DID)으로 검증 + 경쟁사와의 거리 변화에 따른 매장 평균 매출 변화를 회귀로 확인 (**python**) (github: https://github.com/enjoy199664/rossmann-store-sales-DID, kaggle: https://www.kaggle.com/competitions/rossmann-store-sales) ([사용 기법 및 이론 정리](stats_ml_methods/14_rossmann_did.md))

- 매장 유형별로 프로모션을 진행한 날과 진행하지 않은 날 사이에 매출 차이가 있는지 대응표본 T검정으로 검증 + 베이지안 추정과 몬테카를로 시뮬레이션으로 얻은 결과와 비교 + 매장 유형별로 프로모션 효과 자체의 영향 차이가 있는 지 확인 (AB 테스팅 실습) (**python**) (github: https://github.com/enjoy199664/rossmann-store-sales, kaggle: https://www.kaggle.com/competitions/rossmann-store-sales) ([사용 기법 및 이론 정리](stats_ml_methods/13_rossmann.md))

- 심부전 환자들을 사망 전 5년간 담배를 피운 treat 그룹과 담배를 피우지 않은 control 그룹으로 나눈다고 가정했을 때, 두 그룹의 사망률에 실제 차이가 있는가? (가정 AB 테스팅, 일반화 불가능) (**python**)  (github: https://github.com/enjoy199664/Heart_Failure, kaggle: https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data) ([사용 기법 및 이론 정리](stats_ml_methods/12_heart_failure.md))


### 2026-03 ~ 2026-09

- 재구매 확률을 기반으로 하는 아이템 추천 모델 구현 (**sql, python**) (github: https://github.com/enjoy199664/Instacart, kaggle: https://www.kaggle.com/c/instacart-market-basket-analysis/data) ([사용 기법 및 이론 정리](stats_ml_methods/11_instacart.md))

- (API 체험 취소) 외부 API로 가져온 삼성전자 주식 데이터로 변동 군집성을 가정한 로그 수익률 제곱 예측 ML 모델을 구현 + 웹크롤링한 뉴스 기사를 언어모델로 학습시켜 추출한 감성 점수가 로그 수익률 제곱에 영향을 주는 지 확인 + GARCH 예측 모델의 예측값이 머신러닝 모델 예측변수로 써 주는 기여도를 확인 (**python**) (github: https://github.com/enjoy199664/samsung_electronics_stock, 데이터: KRX 정보데이터시스템과 토요경제 (자세한 주소 링크는 깃허브 주소 README 참고)) ([사용 기법 및 이론 정리](stats_ml_methods/10_samsung_stock.md))

- (FastAPI 체험 가능) 외부 API를 통해 수집한 데이터를 사용해 서울시 아파트 매매가 예측 모델을 구축 (github: https://github.com/enjoy199664/seoul_apt_price, 데이터: 공공데이터 포털 자료 (자세한 주소 링크는 깃허브 주소 README 참고)) (**sql, python**) ([사용 기법 및 이론 정리](stats_ml_methods/09_seoul_apt_price.md)) ([Docker API 체험 링크, 체험 예시 데이터는 README 확인](https://seoul-apt-price.onrender.com/docs))

- 모든 매장마다 별개의 부서가 있으며, 부서마다 벌어들이는 주 매출이 다를 때, 매장 x 부서 x 날짜(주) 단위로 매출을 예측할 수 있는 모델 구현 (github: https://github.com/enjoy199664/walmart-recruiting-store-sales-forecasting_modeling, kaggle: https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting) (**sql, python**) ([사용 기법 및 이론 정리](stats_ml_methods/08_walmart_sales_forecasting.md))

- (API 체험 취소) 질문: 모델 학습에 PSM 성향 점수 개념을 도입한다면, 학습 된 모델의 성능이 나아지는가? (**sql, python**) (github: https://github.com/enjoy199664/walmart_data_shift, kaggle: https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting) ([사용 기법 및 이론 정리](stats_ml_methods/07_walmart_date_shift.md))

- 낮은 리뷰 점수의 리뷰 코멘트를 탐색해 점수 하락 요인을 추출 + 해당 요인들이 실제로 리뷰 점수에 얼마나 영향을 주는지 별도 검증 + 리뷰 점수가 낮은 판매자들의 '문제 카테고리'를 분류 (**sql, python**) (github: https://github.com/enjoy199664/olist_brazil, kaggle: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) ([사용 기법 및 이론 정리](stats_ml_methods/06_olist_brazil.md))

- (Tableau 대시보드) 질문: 전체 고객 중 영국 고객층이 약 90% 이상으로 압도적일 때, 비영국 국가 고객을 대상으로 하는 마케팅 전략이나 투자에 대한 필요성이 보이는가? (**python**) (github: https://github.com/enjoy199664/usi_online_retail, kaggle: https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) ([사용 기법 및 이론 정리](stats_ml_methods/05_usi_online_retail.md))

- (FastAPI 체험 가능) 임상 변수를 바탕으로 심장질환 여부를 예측하는 모델을 구축 + 별도로 학습한 이상치 탐지 모델 3종(Isolation Forest, DBSCAN, Autoencoder)의 합의 점수를 기반으로 이상치를 정의하고, 이상치 데이터 제거 전/후 모델 성능 차이를 비교. (**sql, python, R**)  (github: https://github.com/enjoy199664/heart-disease-uci, kaggle: https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data) ([사용 기법 및 이론 정리](stats_ml_methods/04_heart_disease_uci.md)) ([Docker API 체험 링크](https://heart-disease-uci.onrender.com/docs))

- 저평가 집 매물 탐지 (**sql, python**) (github: https://github.com/enjoy199664/undervalued_house, kaggle: https://www.kaggle.com/c/house-prices-advanced-regression-techniques) ([사용 기법 및 이론 정리](stats_ml_methods/03_undervalued_house.md))

- 매장별 물건 카테고리의 시계열 매출 예측을 위한 global 모델 개발 + 시계열 분석/자기상관 구조 결과를 통해 만든 파생변수가 있는 모델과 없는 모델간 RMSLE 평가지표를 비교 (**sql, python**) (github: https://github.com/enjoy199664/store-sales-time-series-forecasting, kaggle: https://www.kaggle.com/competitions/store-sales-time-series-forecasting) ([사용 기법 및 이론 정리](stats_ml_methods/02_store_sales.md))

- 택시 플랫폼의 소요시간 예측 모델 개발 (**sql, python**) (github: https://github.com/enjoy199664/nyc-taxi-trip-duration, kaggle: https://www.kaggle.com/competitions/nyc-taxi-trip-duration) ([사용 기법 및 이론 정리](stats_ml_methods/01_nyc_taxi.md))


## 참고사항

- 대부분의 포트폴리오는 `notebooks` 폴더에 SQL 코드, Python·R 코드, 시각화 결과, 세부 수치가 들어 있습니다. 필요하시면 확인해 주세요. 다만 일부 포트폴리오에는 SQL 코드가 '01_sql' 폴더에 들어 있는 경우도 있습니다. 

- 각 README에는 핵심 결과 요약을 담았고, 일부 포트폴리오는 `docs` 폴더에 더 자세한 결과를 정리해 두었습니다. 필요하시면 참고해 주세요.

- 대부분 SQL, Python, R, Tableau를 연습하는 목적이었기 때문에 기본 틀이 같습니다. SQL로 데이터를 가져오거나 가볍게 정제한 뒤, Python이나 R로 EDA, 핸들링, 분석, 모델링을 진행합니다. 기간이 오래된 학습용 포트폴리오일수록 이 패턴이 뚜렷합니다.

- 코딩이 낯설던 초기 포트폴리오에서는 일부 데이터 핸들링과 SQL 적재에 AI가 작성한 코드를 활용했습니다.

- README는 내용 변경 없이 어색한 문장을 AI에게 교정받았습니다.

- 일부 포트폴리오는 예측 모델 Docker API를 체험할 수 있습니다(Render 체험판). 체험 전에 해당 포트폴리오 README를 꼭 읽어 주세요. 체험 링크도 README에 있습니다.

- [사용 기법 및 이론 정리]는 각 포트폴리오에 쓴 이론과 기법을 정리한 간단한 md 파일이며, 그 포트폴리오에서 새로 적용한 것만 담았습니다.

- 대학교 통계 과정(t검정, ANOVA, 카이제곱 등) 외의 통계·ML 기법은 별도의 교육 기관 없이 독학했습니다. 복습을 꾸준히 하고 있지만 결과 해석의 깊이가 부족할 수 있고, 초기 실습(2026-03 ~ 2026-05) 포트폴리오일수록 그렇습니다. 예를 들면 다음과 같습니다.
  - 효과크기를 주로 Hedges' g로 계산하면서 등분산성 검정을 먼저 하지 않아 결과가 왜곡된 경우
  - ACF/PACF 그래프의 추세·계절성 해석이 틀린 경우
  - adfuller·KPSS에서 상수항 파라미터 적용을 빠뜨린 경우
  - sklearn이나 mlxtend의 변수 선택 패키지를 쓰기 전에 비효율적인 방식으로 변수를 선택한 경우
