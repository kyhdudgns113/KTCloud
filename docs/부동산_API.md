## 한국부동산원_청약홈 분양정보 조회 서비스

- 기본 정보

    - Base URL : `https://api.odcloud.kr/api`

    - Swagger URL : https://infuser.odcloud.kr/api/stages/37000/api-docs?1643022751478

    - 인증키 : `ef3c5b9a29f449293fe70fb28c1f46ce238c9a1d52abb5d2b01eef2edd9e3beb`

        - Header `Authorization` 에 넣거나

        - Query `serviceKey` 에 넣거나 (둘 중 하나. 대소문자 구분)

- 공통 파라미터

    | 이름 | 위치 | 타입 | 필수 | 기본값 | 설명 |
    |------|------|------|------|--------|------|
    | `serviceKey` | query | string | 인증 필수 (헤더 사용시 생략) | - | 인증키 |
    | `Authorization` | header | string | 인증 필수 (쿼리 사용시 생략) | - | 인증키 |
    | `page` | query | integer | 아니오 | 1 | 페이지 번호 |
    | `perPage` | query | integer | 아니오 | 10 | 페이지 크기 |
    | `returnType` | query | string | 아니오 | JSON | `XML` 이면 XML 응답 |

- 공통 응답 래퍼

    | key | 의미 |
    |-----|------|
    | `page` | 현재 페이지 |
    | `perPage` | 페이지 크기 |
    | `totalCount` | 전체 건수 |
    | `currentCount` | 이번 응답 건수 |
    | `matchCount` | 조건 일치 건수 |
    | `data` | 결과 배열. 아래 API별 key 는 이 배열 원소 기준 |

- 공통 응답 코드

    | 코드 | 의미 |
    |------|------|
    | 200 | 성공적으로 수행 됨 |
    | 401 | 인증 정보가 정확 하지 않음 |
    | 500 | API 서버에 문제가 발생하였음 |

검색 조건 파라미터 형식은 `cond[필드명::연산자]` 이다.

- `EQ` : =
- `LIKE` : 포함
- `GT` / `GTE` : > / >=
- `LT` / `LTE` : < / <=

- 요청 URL 예시

    - `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getAPTLttotPblancDetail?serviceKey=ef3c5b9a29f449293fe70fb28c1f46ce238c9a1d52abb5d2b01eef2edd9e3beb&page=1&perPage=10&cond[HOUSE_SECD::EQ]=01&cond[HOUSE_NM::LIKE]=힐스테이트`

---

## 요청 가능한 API 목록

<details>
<summary><h3><strong>APT 분양정보 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호, 공급지역명, 모집공고일 값을 이용하여 APT 분양정보의 상세정보를 제공. (민간사전청약, 신혼희망타운 포함)

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getAPTLttotPblancDetail`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |
    | `cond[HOUSE_NM::LIKE]` | string | 아니오 | 주택명 |
    | `cond[HOUSE_SECD::EQ]` | string | 아니오 | 주택구분코드 (`01` APT, `09` 민간사전청약, `10` 신혼희망타운) |
    | `cond[HOUSE_DTL_SECD::EQ]` | string | 아니오 | 주택상세구분코드 (`01` 민영, `03` 국민) |
    | `cond[SUBSCRPT_AREA_CODE::EQ]` | string | 아니오 | 공급지역코드 |
    | `cond[SUBSCRPT_AREA_CODE_NM::EQ]` | string | 아니오 | 공급지역명 |
    | `cond[HSSPLY_ADRES::LIKE]` | string | 아니오 | 공급위치 |
    | `cond[RCRIT_PBLANC_DE::LT]` | string | 아니오 | 모집공고일 `<` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::LTE]` | string | 아니오 | 모집공고일 `<=` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::GT]` | string | 아니오 | 모집공고일 `>` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::GTE]` | string | 아니오 | 모집공고일 `>=` (YYYY-MM-DD) |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `HOUSE_NM` | 주택명 |
    | `HOUSE_SECD` | 주택구분코드 (`01` APT, `09` 민간사전청약, `10` 신혼희망타운) |
    | `HOUSE_SECD_NM` | 주택구분코드명 |
    | `HOUSE_DTL_SECD` | 주택상세구분코드 (`01` 민영, `03` 국민) |
    | `HOUSE_DTL_SECD_NM` | 주택상세구분코드명 |
    | `RENT_SECD` | 분양구분코드 (`0` 분양주택, `1` 분양전환 가능임대) |
    | `RENT_SECD_NM` | 분양구분코드명 |
    | `SUBSCRPT_AREA_CODE` | 공급지역코드 |
    | `SUBSCRPT_AREA_CODE_NM` | 공급지역명 |
    | `HSSPLY_ZIP` | 공급위치 우편번호 |
    | `HSSPLY_ADRES` | 공급위치 |
    | `TOT_SUPLY_HSHLDCO` | 공급규모 |
    | `RCRIT_PBLANC_DE` | 모집공고일 |
    | `NSPRC_NM` | 신문사 |
    | `RCEPT_BGNDE` | 청약접수시작일 (YYYY-MM-DD) |
    | `RCEPT_ENDDE` | 청약접수종료일 (YYYY-MM-DD) |
    | `SPSPLY_RCEPT_BGNDE` | 특별공급 접수시작일 (YYYY-MM-DD) |
    | `SPSPLY_RCEPT_ENDDE` | 특별공급 접수종료일 (YYYY-MM-DD) |
    | `GNRL_RNK1_CRSPAREA_RCPTDE` | 1순위 해당지역 접수시작일 (YYYY-MM-DD) |
    | `GNRL_RNK1_CRSPAREA_ENDDE` | 1순위 해당지역 접수종료일 (YYYY-MM-DD) |
    | `GNRL_RNK1_ETC_GG_RCPTDE` | 1순위 경기지역 접수시작일 (YYYY-MM-DD) |
    | `GNRL_RNK1_ETC_GG_ENDDE` | 1순위 경기지역 접수종료일 (YYYY-MM-DD) |
    | `GNRL_RNK1_ETC_AREA_RCPTDE` | 1순위 기타지역 접수시작일 (YYYY-MM-DD) |
    | `GNRL_RNK1_ETC_AREA_ENDDE` | 1순위 기타지역 접수종료일 (YYYY-MM-DD) |
    | `GNRL_RNK2_CRSPAREA_RCPTDE` | 2순위 해당지역 접수시작일 (YYYY-MM-DD) |
    | `GNRL_RNK2_CRSPAREA_ENDDE` | 2순위 해당지역 접수종료일 (YYYY-MM-DD) |
    | `GNRL_RNK2_ETC_GG_RCPTDE` | 2순위 경기지역 접수시작일 (YYYY-MM-DD) |
    | `GNRL_RNK2_ETC_GG_ENDDE` | 2순위 경기지역 접수종료일 (YYYY-MM-DD) |
    | `GNRL_RNK2_ETC_AREA_RCPTDE` | 2순위 기타지역 접수시작일 (YYYY-MM-DD) |
    | `GNRL_RNK2_ETC_AREA_ENDDE` | 2순위 기타지역 접수종료일 (YYYY-MM-DD) |
    | `PRZWNER_PRESNATN_DE` | 당첨자발표일 (YYYY-MM-DD) |
    | `CNTRCT_CNCLS_BGNDE` | 계약시작일 (YYYY-MM-DD) |
    | `CNTRCT_CNCLS_ENDDE` | 계약종료일 (YYYY-MM-DD) |
    | `HMPG_ADRES` | 홈페이지주소 |
    | `CNSTRCT_ENTRPS_NM` | 건설업체명(시공사) |
    | `MDHS_TELNO` | 문의처 |
    | `BSNS_MBY_NM` | 사업주체명(시행사) |
    | `MVN_PREARNGE_YM` | 입주예정월 |
    | `SPECLT_RDN_EARTH_AT` | 투기과열지구 |
    | `MDAT_TRGET_AREA_SECD` | 조정대상지역 (`Y` 과열지역, `N` 미대상주택) |
    | `PARCPRC_ULS_AT` | 분양가상한제 |
    | `IMPRMN_BSNS_AT` | 정비사업 |
    | `PUBLIC_HOUSE_EARTH_AT` | 공공주택지구 |
    | `LRSCL_BLDLND_AT` | 대규모 택지개발지구 |
    | `NPLN_PRVOPR_PUBLIC_HOUSE_AT` | 수도권 내 민영 공공주택지구 |
    | `PUBLIC_HOUSE_SPCLW_APPLC_AT` | 공공주택 특별법 적용 여부 |
    | `PBLANC_URL` | 분양정보 URL |

</details>

<details>
<summary><h3><strong>오피스텔/도시형/민간임대/생활숙박시설 분양정보 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호, 주택구분, 모집공고일 값을 이용하여 오피스텔/도시형/민간임대/생활숙박시설 분양정보의 상세정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getUrbtyOfctlLttotPblancDetail`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |
    | `cond[HOUSE_NM::LIKE]` | string | 아니오 | 주택명 |
    | `cond[SEARCH_HOUSE_SECD::EQ]` | string | 아니오 | 주택구분 (`0201` 도시형생활주택, `0202` 오피스텔, `0203` 민간임대, `0204` 생활형숙박시설, `0303` 공공지원민간임대) |
    | `cond[SUBSCRPT_AREA_CODE::EQ]` | string | 아니오 | 공급지역코드 |
    | `cond[HSSPLY_ADRES::LIKE]` | string | 아니오 | 공급위치 |
    | `cond[RCRIT_PBLANC_DE::LT]` | string | 아니오 | 모집공고일 `<` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::LTE]` | string | 아니오 | 모집공고일 `<=` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::GT]` | string | 아니오 | 모집공고일 `>` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::GTE]` | string | 아니오 | 모집공고일 `>=` (YYYY-MM-DD) |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `HOUSE_NM` | 주택명 |
    | `HOUSE_SECD` | 주택구분코드 (`02` 도시형/오피스텔/생활숙박시설/민간임대) |
    | `HOUSE_SECD_NM` | 주택구분코드명 |
    | `HOUSE_DTL_SECD` | 주택상세구분코드 (`01` 도시형생활주택, `02` 오피스텔, `03` 민간임대, `04` 생활형숙박시설) |
    | `HOUSE_DTL_SECD_NM` | 주택상세구분코드명 |
    | `SEARCH_HOUSE_SECD` | 주택구분 (`0201` 도시형생활주택, `0202` 오피스텔, `0203` 민간임대, `0204` 생활형숙박시설, `0303` 공공지원민간임대) |
    | `SUBSCRPT_AREA_CODE` | 공급지역코드 |
    | `SUBSCRPT_AREA_CODE_NM` | 공급지역명 |
    | `HSSPLY_ZIP` | 공급위치 우편번호 |
    | `HSSPLY_ADRES` | 공급위치 |
    | `TOT_SUPLY_HSHLDCO` | 공급규모 |
    | `RCRIT_PBLANC_DE` | 모집공고일 (YYYY-MM-DD) |
    | `NSPRC_NM` | 신문사 |
    | `SUBSCRPT_RCEPT_BGNDE` | 청약접수시작일 |
    | `SUBSCRPT_RCEPT_ENDDE` | 청약접수종료일 |
    | `PRZWNER_PRESNATN_DE` | 당첨자발표일 |
    | `CNTRCT_CNCLS_BGNDE` | 계약시작일 |
    | `CNTRCT_CNCLS_ENDDE` | 계약종료일 |
    | `HMPG_ADRES` | 홈페이지주소 |
    | `BSNS_MBY_NM` | 사업주체명(시행사) |
    | `MDHS_TELNO` | 문의처 |
    | `MVN_PREARNGE_YM` | 입주예정월 |
    | `PBLANC_URL` | 모집공고 URL |

</details>

<details>
<summary><h3><strong>APT 잔여세대 분양정보 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호, 주택구분코드, 모집공고일 값을 이용하여 APT 잔여세대 분양정보의 상세 정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getRemndrLttotPblancDetail`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |
    | `cond[HOUSE_NM::LIKE]` | string | 아니오 | 주택명 |
    | `cond[HOUSE_SECD::EQ]` | string | 아니오 | 주택구분코드 (`04` 무순위, `06` 불법행위 재공급) |
    | `cond[SUBSCRPT_AREA_CODE::EQ]` | string | 아니오 | 공급지역코드 |
    | `cond[HSSPLY_ADRES::LIKE]` | string | 아니오 | 공급위치 |
    | `cond[RCRIT_PBLANC_DE::LT]` | string | 아니오 | 모집공고일 `<` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::LTE]` | string | 아니오 | 모집공고일 `<=` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::GT]` | string | 아니오 | 모집공고일 `>` (YYYY-MM-DD) |
    | `cond[RCRIT_PBLANC_DE::GTE]` | string | 아니오 | 모집공고일 `>=` (YYYY-MM-DD) |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `HOUSE_NM` | 주택명 |
    | `HOUSE_SECD` | 주택구분코드 (`04` 무순위, `06` 불법행위 재공급) |
    | `HOUSE_SECD_NM` | 주택구분코드명 |
    | `SUBSCRPT_AREA_CODE` | 공급지역코드 |
    | `SUBSCRPT_AREA_CODE_NM` | 공급지역명 |
    | `HSSPLY_ZIP` | 공급위치 우편번호 |
    | `HSSPLY_ADRES` | 공급위치 |
    | `TOT_SUPLY_HSHLDCO` | 공급규모 |
    | `RCRIT_PBLANC_DE` | 모집공고일 (YYYY-MM-DD) |
    | `NSPRC_NM` | 신문사 |
    | `SUBSCRPT_RCEPT_BGNDE` | 청약접수시작일 |
    | `SUBSCRPT_RCEPT_ENDDE` | 청약접수종료일 |
    | `SPSPLY_RCEPT_BGNDE` | 특별공급접수시작일 |
    | `SPSPLY_RCEPT_ENDDE` | 특별공급접수종료일 |
    | `GNRL_RCEPT_BGNDE` | 일반공급접수 시작일 |
    | `GNRL_RCEPT_ENDDE` | 일반공급접수 종료일 |
    | `PRZWNER_PRESNATN_DE` | 당첨자발표일 |
    | `CNTRCT_CNCLS_BGNDE` | 계약시작일 |
    | `CNTRCT_CNCLS_ENDDE` | 계약종료일 |
    | `HMPG_ADRES` | 홈페이지주소 |
    | `BSNS_MBY_NM` | 사업주체명(시행사) |
    | `MDHS_TELNO` | 문의처 |
    | `MVN_PREARNGE_YM` | 입주예정월 |
    | `PBLANC_URL` | 모집공고 URL |

</details>

<details>
<summary><h3><strong>APT 분양정보 주택형별 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호 값을 이용하여 APT 분양정보 주택형별 상세정보를 제공. 특별공급-청년, 신생아 세대수는 공공주택일 경우만 해당. (`HOUSE_DTL_SECD='03'` 이고 `PUBLIC_HOUSE_SPCLW_APPLC_AT='Y'` 이면 공공주택)

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getAPTLttotPblancMdl`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `MODEL_NO` | 모델번호 |
    | `HOUSE_TY` | 주택형 |
    | `SUPLY_AR` | 공급면적 |
    | `SUPLY_HSHLDCO` | 일반공급세대수 |
    | `SPSPLY_HSHLDCO` | 특별공급세대수 |
    | `MNYCH_HSHLDCO` | 특별공급-다자녀가구 세대수 |
    | `NWWDS_HSHLDCO` | 특별공급-신혼부부 세대수 |
    | `LFE_FRST_HSHLDCO` | 특별공급-생애최초 세대수 |
    | `OLD_PARNTS_SUPORT_HSHLDCO` | 특별공급-노부모부양 세대수 |
    | `INSTT_RECOMEND_HSHLDCO` | 특별공급-기관추천 세대수 |
    | `ETC_HSHLDCO` | 특별공급-기타 세대수 |
    | `TRANSR_INSTT_ENFSN_HSHLDCO` | 특별공급-이전기관 세대수 |
    | `YGMN_HSHLDCO` | 특별공급-청년 세대수 |
    | `NWBB_HSHLDCO` | 특별공급-신생아 세대수 |
    | `LTTOT_TOP_AMOUNT` | 공급금액(분양최고금액) (단위:만원) |

</details>

<details>
<summary><h3><strong>오피스텔/도시형/민간임대/생활숙박시설 분양정보 주택형별 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호 값을 이용하여 오피스텔/도시형/민간임대/생활숙박시설 분양정보 주택형별 상세정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getUrbtyOfctlLttotPblancMdl`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `MODEL_NO` | 모델번호 |
    | `GP` | 군 |
    | `TP` | 타입 |
    | `EXCLUSE_AR` | 전용면적 |
    | `SUPLY_HSHLDCO` | 공급세대수 |
    | `SUPLY_AMOUNT` | 공급금액(분양최고금액) (단위:만원) |
    | `SUBSCRPT_REQST_AMOUNT` | 청약신청금 (단위:만원) |

</details>

<details>
<summary><h3><strong>APT 잔여세대 분양정보 주택형별 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호 값을 이용하여 APT 잔여세대 분양정보 주택형별 상세 정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getRemndrLttotPblancMdl`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `MODEL_NO` | 모델번호 |
    | `HOUSE_TY` | 모델타입 |
    | `SUPLY_AR` | 공급면적 |
    | `SUPLY_HSHLDCO` | 일반공급세대수 |
    | `SPSPLY_HSHLDCO` | 특별공급세대수 |
    | `LTTOT_TOP_AMOUNT` | 공급금액(분양최고금액) (단위:만원) |

</details>

<details>
<summary><h3><strong>공공지원 민간임대 분양정보 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호, 모집공고일 값을 이용하여 공공지원 민간임대 분양정보의 상세정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getPblPvtRentLttotPblancDetail`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |
    | `cond[HOUSE_NM::LIKE]` | string | 아니오 | 주택명 |
    | `cond[HOUSE_SECD::EQ]` | string | 아니오 | 주택구분코드 (`03` 공공지원민간임대) |
    | `cond[HSSPLY_ADRES::LIKE]` | string | 아니오 | 공급위치 |
    | `cond[RCRIT_PBLANC_DE::LT]` | string | 아니오 | 모집공고일 `<` (YYYYMMDD) |
    | `cond[RCRIT_PBLANC_DE::LTE]` | string | 아니오 | 모집공고일 `<=` (YYYYMMDD) |
    | `cond[RCRIT_PBLANC_DE::GT]` | string | 아니오 | 모집공고일 `>` (YYYYMMDD) |
    | `cond[RCRIT_PBLANC_DE::GTE]` | string | 아니오 | 모집공고일 `>=` (YYYYMMDD) |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `HOUSE_NM` | 주택명 |
    | `HOUSE_SECD` | 주택구분코드 (`03` 공공지원민간임대) |
    | `HOUSE_SECD_NM` | 주택구분코드명 |
    | `HOUSE_DETAIL_SECD` | 주택상세구분코드 (`03` 공공지원민간임대) |
    | `HOUSE_DETAIL_SECD_NM` | 주택상세구분코드명 |
    | `SEARCH_HOUSE_SECD` | 주택구분 (`0303` 공공지원민간임대) |
    | `SUBSCRPT_AREA_CODE` | 공급지역코드 |
    | `SUBSCRPT_AREA_CODE_NM` | 공급지역명 |
    | `RCRIT_PBLANC_DE` | 모집공고일 (YYYYMMDD) |
    | `NSPRC_NM` | 신문사 |
    | `SUBSCRPT_RCEPT_BGNDE` | 청약접수시작일 |
    | `SUBSCRPT_RCEPT_ENDDE` | 청약접수종료일 |
    | `PRZWNER_PRESNATN_DE` | 당첨자발표일 |
    | `HSSPLY_ZIP` | 공급위치 우편번호 |
    | `HSSPLY_ADRES` | 공급위치 |
    | `TOT_SUPLY_HSHLDCO` | 공급규모 |
    | `CNTRCT_CNCLS_BGNDE` | 계약시작일 |
    | `CNTRCT_CNCLS_ENDDE` | 계약종료일 |
    | `HMPG_ADRES` | 홈페이지주소 |
    | `BSNS_MBY_NM` | 사업주체명(시행사) |
    | `MDHS_TELNO` | 문의처 |
    | `MVN_PREARNGE_YM` | 입주예정월 (YYYYMM) |
    | `PBLANC_URL` | 분양정보 URL |

</details>

<details>
<summary><h3><strong>공공지원 민간임대 분양정보 주택형별 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호 값을 이용하여 공공지원 민간임대 분양정보의 주택형별 상세정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getPblPvtRentLttotPblancMdl`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `MODEL_NO` | 모델번호 |
    | `GP` | 군 |
    | `TP` | 타입 |
    | `EXCLUSE_AR` | 전용면적 |
    | `SUPLY_AR` | 공급면적 |
    | `CNTRCT_AR` | 계약면적 |
    | `SUPLY_HSHLDCO` | 공급세대수 |
    | `GNSPLY_HSHLDCO` | 일반공급 세대수 |
    | `SPSPLY_YGMN_HSHLDCO` | 특별공급 청년 세대수 |
    | `SPSPLY_NEW_MRRG_HSHLDCO` | 특별공급 신혼 세대수 |
    | `SPSPLY_AGED_HSHLDCO` | 특별공급 고령자 세대수 |
    | `SUPLY_AMOUNT` | 공급금액(분양최고금액) (단위:만원) |
    | `SUBSCRPT_REQST_AMOUNT` | 청약신청금 (단위:만원) |

</details>

<details>
<summary><h3><strong>임의공급 분양정보 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호, 모집공고일 값을 이용하여 임의공급 분양정보의 상세정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getOPTLttotPblancDetail`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |
    | `cond[HOUSE_NM::LIKE]` | string | 아니오 | 주택명 |
    | `cond[SUBSCRPT_AREA_CODE::EQ]` | string | 아니오 | 공급지역코드 |
    | `cond[HSSPLY_ADRES::LIKE]` | string | 아니오 | 공급위치 |
    | `cond[RCRIT_PBLANC_DE::LT]` | string | 아니오 | 모집공고일 `<` (YYYYMMDD) |
    | `cond[RCRIT_PBLANC_DE::LTE]` | string | 아니오 | 모집공고일 `<=` (YYYYMMDD) |
    | `cond[RCRIT_PBLANC_DE::GT]` | string | 아니오 | 모집공고일 `>` (YYYYMMDD) |
    | `cond[RCRIT_PBLANC_DE::GTE]` | string | 아니오 | 모집공고일 `>=` (YYYYMMDD) |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `HOUSE_NM` | 주택명 |
    | `HOUSE_SECD` | 주택구분코드 |
    | `HOUSE_SECD_NM` | 주택구분코드명 |
    | `SUBSCRPT_AREA_CODE` | 공급지역코드 |
    | `SUBSCRPT_AREA_CODE_NM` | 공급지역명 |
    | `HSSPLY_ZIP` | 공급위치 우편번호 |
    | `HSSPLY_ADRES` | 공급위치 |
    | `TOT_SUPLY_HSHLDCO` | 공급규모 |
    | `RCRIT_PBLANC_DE` | 모집공고일 (YYYYMMDD) |
    | `SUBSCRPT_RCEPT_BGNDE` | 청약접수 시작일 |
    | `SUBSCRPT_RCEPT_ENDDE` | 청약접수 종료일 |
    | `SPSPLY_RCEPT_BGNDE` | 특별공급접수 시작일 |
    | `SPSPLY_RCEPT_ENDDE` | 특별공급접수 종료일 |
    | `GNRL_RCEPT_BGNDE` | 일반공급접수 시작일 |
    | `GNRL_RCEPT_ENDDE` | 일반공급접수 종료일 |
    | `PRZWNER_PRESNATN_DE` | 당첨자발표일 |
    | `CNTRCT_CNCLS_BGNDE` | 계약시작일 |
    | `CNTRCT_CNCLS_ENDDE` | 계약종료일 |
    | `HMPG_ADRES` | 홈페이지주소 |
    | `BSNS_MBY_NM` | 사업주체명(시행사) |
    | `MDHS_TELNO` | 문의처 |
    | `MVN_PREARNGE_YM` | 입주예정월 |
    | `PBLANC_URL` | 분양정보 URL |

</details>

<details>
<summary><h3><strong>임의공급 분양정보 주택형별 상세조회</strong></h3></summary>

- 상세설명 : 주택관리번호, 공고번호 값을 이용하여 임의공급 분양정보의 주택형별 상세정보를 제공

- HTTP Method : GET

- url : `https://api.odcloud.kr/api/ApplyhomeInfoDetailSvc/v1/getOPTLttotPblancMdl`

- 파라미터 정보 : 공통 파라미터 + 아래 조건

    | 이름 | 타입 | 필수 | 설명 |
    |------|------|------|------|
    | `cond[HOUSE_MANAGE_NO::EQ]` | string | 아니오 | 주택관리번호 |
    | `cond[PBLANC_NO::EQ]` | string | 아니오 | 공고번호 |

- 서버 응답 코드 : 200 / 401 / 500 (공통과 동일)

- data key

    | key | 의미 |
    |-----|------|
    | `HOUSE_MANAGE_NO` | 주택관리번호 |
    | `PBLANC_NO` | 공고번호 |
    | `MODEL_NO` | 모델번호 |
    | `HOUSE_TY` | 주택형 |
    | `SUPLY_HSHLDCO` | 일반공급세대수 |
    | `LTTOT_TOP_AMOUNT` | 공급금액(분양최고금액) (단위:만원) |

</details>
