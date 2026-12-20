# ai_math — 서울 대학가 상권의 학기·방학 효과

인공지능수학 기말 프로그래밍 과제용 데이터와 노트북.

## data/
| 파일 | 내용 | 행 수 |
|---|---|---|
| `seoul_district_sales_quarterly.csv` | 상권 × 분기 추정매출 합계 (업종 합산). 2021Q1~2025Q4 | 31,415 |
| `seoul_districts.csv` | 상권 코드·이름·종류·자치구·행정동·중심 좌표(m)·면적 | 1,650 |
| `seoul_universities.csv` | 서울 소재 대학 38곳 좌표 (위경도, 같은 좌표계의 m 좌표) | 38 |

### 열 설명
- `quarter`: 기준 년분기 (예: 20211 = 2021년 1분기)
- `sales`, `txn_count`: 당월(분기) 매출 금액(원), 매출 건수
- `sales_weekday` / `sales_weekend`, `sales_male` / `sales_female`, `sales_age10` … `sales_age60plus`: 구분별 매출 금액(원)
- `x_m`, `y_m`: Korea 2000 중부원점 TM 좌표 (미터, 원점 경도 127°, 위도 38°, false easting 200,000, false northing 500,000)

## 출처와 라이선스
- 매출: 서울 열린데이터광장, 「서울시 상권분석서비스(추정매출-상권)」 OA-15572 (2021~2025 파일). 신한카드 결제 기반 추정매출. 상권 × 분기로 합산하고 일부 열만 남김.
- 상권 좌표: 서울 열린데이터광장, 「서울시 상권분석서비스(영역-상권)」 OA-15560 셰이프파일의 속성표.
- 서울 열린데이터광장 데이터는 출처를 밝히고 이용 가능(이용허락범위 제한 없음).
- 대학 좌표: © OpenStreetMap contributors, Nominatim 검색 결과. Open Database License (ODbL 1.0) — `seoul_universities.csv`는 ODbL로 배포. 홍익대학교는 정문 앞 버스정류장 좌표.
