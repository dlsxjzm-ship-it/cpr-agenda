# 1차 추적 소스 목록 (검증 로그)

최종 점검: 2026-12-27 (Asia/Seoul) · 점검 방법: `curl -L` HTTP 상태 확인 및 일부 `web_fetch` 원문 확인

- 이 문서는 대시보드(`index.html`)의 **소스 · 운영 규칙** 탭과 함께 쓰는 원본 목록입니다.
- 1차 소스(국회·정부·기업 공식·연구기관·행사 공식)를 우선 조회하고, 주요 언론 보도는 사실 확인·시점 기록용으로만 병행합니다.
- 아래 표에 없는 비주류 매체·개인 블로그·커뮤니티 글은 근거로 쓰지 않습니다.

## 1. 정책 · 국회 PR — 1차 소스

| 분류 | 소스 | 주소 | 주 용도 | 2026-12-27 상태 |
|---|---|---|---|---|
| 국회 | 국회 의안정보시스템 | https://likms.assembly.go.kr/ | 법안 발의·의안번호·소관위 심사·처리 상태 | HTTP 200 |
| 국회 | 국회 입법예고포털 | https://pal.assembly.go.kr/ | 의원·부처 입법예고, 의견제출 기간 | HTTP 200 |
| 국회 | 대한민국 국회 | https://www.assembly.go.kr/ | 본회의·상임위(과방위·문체위) 일정·회의록·의결 | HTTP 200 |
| 정부 | 과학기술정보통신부 | https://www.msit.go.kr/ | 침해사고 조사·합동조사단·정보보호·유료방송 정책 | HTTP 200 |
| 정부 | 문화체육관광부 | https://www.mcst.go.kr/ | 콘텐츠·영화 홀드백·세제·한류 정책 | HTTP 200 |
| 정부 | 방송미디어통신위원회 | https://www.kmcc.go.kr/ | 방송·OTT 규제, 사회적 협의체, 해외 OTT 조사, 시정명령 | HTTP 200 (구 `kcc.go.kr`도 이 주소로 연결) |
| 정부 | 대한민국 정책브리핑 | https://www.korea.kr/ | 부처 보도자료·브리핑 원문 | HTTP 200 |
| 정부 | 방송통계포털 | https://www.mediastat.or.kr/ | 방송산업 실태조사·해외 OTT 시장·이용행태 조사 보고서 | HTTP 200 |
| 정부 | 개인정보보호위원회 | https://pipc.go.kr/ | 전체회의 결과·과징금·시정명령 | HTTP 200 |
| 정부 | 한국인터넷진흥원(KISA) | https://www.kisa.or.kr/ | 침해사고 대응·정보보호 공시 | HTTP 200 |
| 연구·분석 | 국회입법조사처(NARS) | https://www.nars.go.kr/ | 이슈별 입법·정책 분석 리포트 | HTTP 200 |
| 연구·분석 | 국회예산정책처(NABO) | https://www.nabo.go.kr/ | 기금·세제·재정 분석 | HTTP 200 |
| 연구·분석 | 정보통신정책연구원(KISDI) | https://www.kisdi.re.kr/ | 방송통신·OTT 정책 연구보고서 | HTTP 200 |
| 연구·분석 | 한국콘텐츠진흥원(KOCCA) | https://www.kocca.kr/ | 콘텐츠 산업 통계·해외진출·이용행태 | HTTP 200 |
| 기업·협회 | 한국정보보호산업협회(KISIA) | https://www.kisia.or.kr/ | 정보보호의 날·산업인의 밤 공지, 산업 통계 | HTTP 200 |

### 이번 구축에서 새로 발굴·검증한 추천 소스

| 소스 | 주소 | 추천 이유 | 활용법 |
|---|---|---|---|
| 국회입법조사처(NARS) | https://www.nars.go.kr/ | 통합미디어법·OTT 규율체계 같은 구조적 배경을 1차 정리로 확인 | 이슈명 검색 → 입법·정책보고서 링크를 아젠다 배경에 인용 |
| 국회예산정책처(NABO) | https://www.nabo.go.kr/ | 방발기금·세액공제의 재정 추계·제도 분석 | 기금·조세 관련 재정·경제 이슈 보고서 검색 |
| 정보통신정책연구원(KISDI) | https://www.kisdi.re.kr/ | 해외 규제 비교·산업 분석 | OTT·방발기금·해외 규제 키워드 검색 |
| 한국콘텐츠진흥원(KOCCA) | https://www.kocca.kr/ | 콘텐츠 산업 통계·수출 논리의 공공 통계 근거 | 콘텐츠산업 동향·통계 메뉴 |
| 방송통계포털(mediastat) | https://www.mediastat.or.kr/ | 방미통위 해외 OTT 조사·방송산업 실태조사 원문 | 해외 OTT 이용행태조사 메뉴에서 국가별 데이터·보고서 확인 |
| 한국정보보호산업협회(KISIA) | https://www.kisia.or.kr/ | 보안 쇄신 PR의 연간 무대(정보보호의 날 7/14 등) 사전 확보 | 공지사항·행사 게시판 |

## 2. 보안 쇄신 이행 PR — 기업 공식 · 기관 · 행사

| 분류 | 소스 | 주소 | 주 용도 | 2026-12-27 상태 |
|---|---|---|---|---|
| 기업 공식 | SK텔레콤 뉴스룸 | https://news.sktelecom.com/ | 보도자료·위원회 인터뷰·칼럼·백서 | HTTP 200 |
| 기업 공식 | SK텔레콤 정보보호백서 2025 (PDF) | https://www.sktelecom.com/img/pds/persist_biz/2026/SKT_%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8%EB%B0%B1%EC%84%9C_2025.pdf | 창사 첫 정보보호백서(추천사 6인) | HTTP 200 |
| 기업 공식 | KT 공식 블로그(케이티뷰 포커스) | https://presskt.blogspot.com/ | 자문위원장 Q&A 등 회사 채널 | HTTP 200 |
| 기업 공식 | LG유플러스 뉴스룸 | https://news.lguplus.com/ | 정보보호백서·보안퍼스트·U+SASE | HTTP 200 |
| 기업 공식 | 쿠팡 뉴스룸 | https://news.coupang.com/ | 대표·의장 사과문·보상안 | URL 확인(일부 네트워크에서 403 — `web_fetch`로 원문 확인) |
| 기업 공식 | 쿠팡 개인정보·보안 현황 | https://privacy.coupang.com/ko/security/status/ | ISMS-P·ISO 27001·27701 인증 현황 | HTTP 200 |
| 기업 공식 | 티빙 공지(고객센터) | https://www.tving.com/ | 공지사항·사고 관련 공식 안내(예: 2026-06-03 1차 사과문) | HTTP 200 |
| 정부 | 과학기술정보통신부 | https://www.msit.go.kr/ | 침해사고 조사·합동조사단·직권조사 | HTTP 200 |
| 정부 | 개인정보보호위원회 | https://pipc.go.kr/ | 제재·시정명령 | HTTP 200 |
| 정부 | 한국인터넷진흥원 | https://www.kisa.or.kr/ | 침해사고 대응·공시 | HTTP 200 |
| 정부 | 대한민국 정책브리핑 | https://www.korea.kr/ | 부처 브리핑 원문 | HTTP 200 |
| 협회 | 한국정보보호산업협회 | https://www.kisia.or.kr/ | 정보보호의 날·시상 | HTTP 200 |
| 행사 공식 | ISEC 2027 | https://www.isecconference.org/2027/kor/intro01.html | 2027-08-25~26, 킨텍스 제1전시장 2홀 | HTTPS 인증서 체인 이슈로 curl 실패 → `web_fetch`로 내용 확인(정상) |
| 행사 공식 | PIS FAIR 2026 | https://www.pisfair.org/2026/intro01.html?kind=1 | 2026-06-22~23 (2027년 정례·미공고) | curl 실패(인증서 체인) → 2026-12-22 조사에서 원문 확인 |
| 행사 공식 | SECON 2027 | https://www.seconexpo.com/2027/kor/main.asp | 2027-03-17~19, 킨텍스 | curl 실패(인증서 체인) → 2026-12-22 조사에서 원문 확인 |
| 행사 공식 | CISO KOREA 2026 | https://www.cisokorea.org/ck/2026/ | 2026년 753명 (2027년 정례·미공고) | curl 실패(인증서 체인) → 2026-12-22 조사에서 원문 확인 |
| 보안 전문지 | 데일리시큐 | https://www.dailysecu.com/ | ISDP·K-CTI·ZTR·KCSCON·AIS 일정·발표 보도 | HTTP 200 |
| 보안 전문지 | 보안뉴스 | https://www.boannews.com/ | CPO 워크숍·PIS FAIR·CISO 인터뷰 | HTTP 200 |

### 보안 쇄신 PR에서 "공개 확인 안 됨"으로 남긴 항목

- 통합미디어법 사회적 협의체 추진(2026-11-25 발표)의 1차 원문 URL — 다음 갱신 때 방미통위·국회 원문으로 보강.
- 넷플릭스 '45일 극장 개봉창' 시험 — 해외 매체 분석(Motley Fool) 기준이며 공식 발표는 확인되지 않음.
- NHN클라우드·페이코 합조단 구성 여부 — 2026-12-11 보도 기준 과기정통부 "예의주시" 단계로만 확인.

## 3. 갱신 시 점검 순서 (요약)

1. **국회**: 의안정보시스템에서 추적 의안번호(2219343·2218959·2212929·2214148) 처리 상태 → 국회 본회의·상임위 일정.
2. **정부**: 정책브리핑·부처 보도자료(과기정통부·문체부·방미통위·개보위) → 방송통계포털 새 보고서.
3. **기업 공식**: SKT 뉴스룸·KT 블로그·LG유플러스 뉴스룸·쿠팡 뉴스룸·쿠팡 보안 페이지·티빙 공지.
4. **보안 행사**: 데일리시큐·보안뉴스·ISEC/PIS FAIR/SECON 공식 페이지.
5. **주요 언론**: 새 사실이 확인된 경우에만 인라인 링크와 함께 기사 추가.

## 4. 정책 원문 보강 (2027-01-01 확인)

- [Google · Google Play 수수료](https://support.google.com/googleplay/android-developer/answer/16954621?hl=ko) — 한국 적용일·정기결제 및 외부 결제 요율
- [방송미디어통신위원회 · 앱 마켓 시정명령 후속 설명](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156792138) — 구글 외부결제 개편 예고
- [문화체육관광부 · 한중 문화로 가까이 협의체](https://www.mcst.go.kr/site/s_notice/press/pressView.jsp?pSeq=22935) — 출범 및 첫 회의
- [산업통상부 · 한중 FTA 서비스·투자 후속 협상](https://www.motir.go.kr/kor/article/ATCL8764a1224/155119262/view) — 협상 타결과 후속 절차

## 5. 공시 및 정책 이력 교차 확인 (2027-01-02)

- [KISA · 티빙 2025년 자율 공시(3018번)](https://safe.kisa.or.kr/kr/publish/list.do?pageIndex=88)
- [Google Play · 결제 선택 프로그램 가입 및 거래 요건](https://support.google.com/googleplay/android-developer/answer/17161464?hl=en)
- [방미통위 · 해외 OTT 시장·이용행태 조사(12월 24일)](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156795312&pWiseMinistry=ministryNews&repCode=C00005&repCodeType=%EC%A0%95%EB%B6%80%EB%B6%80%EC%B2%98)
- [방미통위 · 미디어 기본사회 추진 방안(12월 23일)](https://www.kmcc.go.kr/user.do?boardId=1113&boardSeq=70071&dc=K00000200&mode=view&page=A05030000)
- [방미통위 · 2027년 OTT 해외진출 지원 수행기관 공모(444번)](https://www.kmcc.go.kr/user.do?boardId=1043&cp=2&ctx=&dc=K05040000&nop=10&page=A05040000&searchKey=ALL&searchVal=)
- [방미통위 · 해외진출 지원 업무계획](https://www.kmcc.go.kr/download.do?fileSeq=72691#page=16)
- [국모 · 의안 2224072 발의·회부(국회 공개데이터 재현)](https://www.kukmo.com/bills/22/2224072)
- [캣벨 · 의안 2224072 제안이유·조문 재현](https://catbell.org/bills/2224072/text)
- [방미통위 · 2027년 확정 예산](https://www.kmcc.go.kr/download.do?fileSeq=72888#page=5)
- [국회예산정책처 · 2026년 예산 이관](https://www.nabo.go.kr/board/file/down.do?fid=33318997#page=75)
- [방미통위 · 2025년·2026년 방발기금 비교](https://www.kmcc.go.kr/download.do?fileSeq=62204#page=6)
