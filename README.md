# 개인 브랜드 웹서비스 기획·구현 · 온라인 자료실

교재 「개인 브랜드 웹서비스 기획·구현」(2026년 12월 9일~11일)과 함께 쓰는 온라인 자료실입니다. 이 첫 화면이 **교재와 자료실을 잇는 표**입니다.

- 교재에서 `→ 온라인 가이드: 「이름」` 표시를 봤다면, 아래 표에서 같은 **절**을 찾으세요. 가이드 이름은 교재와 글자 하나까지 같습니다. 교재 부록 A 첫 쪽의 「온라인 가이드 목록」과 같은 짝입니다.
- 「교재 쪽」은 그 절이 시작하는 쪽입니다.
- 「함께 쓰는 자료」 열은 그 절에서 같이 여는 것입니다.
  - **워크시트:** 내 작업 폴더의 `worksheet.md`에서 그 이름의 칸을 엽니다.
  - **프롬프트 킷:** 교재에서 「지시문 킷」이라고 부르는 자료입니다. 그 이름의 지시문을 복사합니다.
- 도구 화면은 자주 바뀝니다. 교재의 부록 A로 흐름을 잡고, 실제 버튼 위치는 여기서 확인하세요.
- 실습 중에 막히면 [막혔을 때 모음](help/stuck-guide.md)부터 보세요.

## 처음 오셨다면

1. 이 자료실 주소 `https://wild-mental.github.io/ax-wave-personal-brand-wildmental/`를 즐겨찾기에 넣습니다.
2. 수업 전에 [사전 안내](pre-course-notice.md)를 따라 준비합니다. 사전 과제로 내 컴퓨터에 작업 폴더 `personal-brand-site/`를 만들고, 텍스트 이력서를 `resume.md`로 저장해 옵니다.
3. 첫날 GitHub에서 **비공개(Private)** 저장소 `personal-brand-site`를 새로 만듭니다.
4. 자료실 원본(이 자료실의 GitHub 화면)에서 워크시트 원본 [worksheet.md][ws]를 열고 **Copy raw file**로 전체를 복사해, 내 저장소에 같은 이름 `worksheet.md`로 붙여 넣습니다.
5. 내 저장소의 **Settings → Collaborators → Add people**에서 강사 GitHub 아이디 `wild-mental`을 초대합니다.
6. 내 저장소의 `worksheet.md`를 **Download raw file**로 작업 폴더 `personal-brand-site/`에 내려받고, Claude Code 데스크톱 앱에서 그 폴더를 엽니다. 사흘 동안 채우는 것은 이 작업 폴더의 `worksheet.md`이고, 저장소는 하루를 마칠 때 작업 폴더의 파일을 올리는 보관 공간입니다.

단계별 순서와 막혔을 때 할 일은 「[작업 폴더와 비공개 저장소 준비 가이드](guides/workspace-repo-setup-guide.md)」에 있습니다(교재 1.1절 · 부록 A-1).

## 수업 전에

| 교재 쪽 | 자료 |
|---|---|
| 3 · 44 · 49 | [사전 안내](pre-course-notice.md) — GitHub 계정, Claude Code 데스크톱 앱, Node.js 설치, Vercel 가입과 로그인, 이미지 생성 AI 계정, 사전 과제(텍스트 이력서), 앞 과목에서 만든 나만의 DESIGN.md |

## 내려받고 여는 자료

| 교재 쪽 | 자료 | 쓰는 날 | 어디서 |
|---|---|---|---|
| 3 · 49 | 텍스트 이력서 양식과 작성 예 | 수업 전 (사전 과제) | [텍스트 이력서 양식][resume-template]을 내려받아 작업 폴더에 `resume.md`로 저장. 작성 예는 [백유림 텍스트 이력서][resume-example](가상 인물) ([작성 가이드](guides/text-resume-guide.md)) |
| 9 · 49 · 50 | 워크시트 원본 | Day 1~3 | [worksheet.md][ws]를 내 **Private** 저장소 `personal-brand-site`에 옮겨 두고 작업 폴더로 내려받아 채움 ([시작하는 법][ws-start] · 교재 부록 A-1) |
| 3 · 9~47 · 49 | 프롬프트 킷 | Day 1~3 | [Claude Code 프롬프트 킷][kit] — 교재 [실습 안내]에 나오는 지시문 17개의 전체 문장 |
| — | 중심 예제 백유림의 개인 브랜드 사이트 | Day 1~3 | 백유림 데모 사이트(중심 예제, 교육용 가상 인물): [baek-yurim-demo.vercel.app](https://baek-yurim-demo.vercel.app) |

교재와 이 자료실의 중심 예제 **백유림**은 수업을 위해 만든 **가상 인물**입니다. 이름 · 소속 · 경력 · 수치는 모두 지어낸 것이고, 사진은 생성 이미지입니다.

## 참고 사례 (공개 페이지)

교재에 실은 참고 사례 화면은 아래 공개 페이지에서 직접 볼 수 있습니다. 페이지는 교재를 만든 뒤 바뀔 수 있습니다.

| 참고 사례 | 교재 절 | 주소 |
|---|---|---|
| PBJ Working 개인 브랜드 사이트 | 1.2 · 1.5 · 1.6 · 2.3 · 3.2 | https://www.pbjworking.com/ |
| Apple Mac Studio 상품 소개 페이지 | 1.5 · 2.3 · 2.6 | https://www.apple.com/kr/mac-studio/ |
| Apple MacBook Pro 상품 소개 페이지 | 1.8 · 2.3 · 2.5 | https://www.apple.com/kr/macbook-pro/proled-xdr-display/ |

## 온라인 가이드

### 도구 조작 (교재 부록 A)

| 교재 절 | 교재 쪽 | 온라인 가이드 | 함께 쓰는 자료 |
|---|---|---|---|
| 부록 A-1 | 50 | [작업 폴더와 비공개 저장소 준비 가이드](guides/workspace-repo-setup-guide.md) | [워크시트][ws] 원본 · [프롬프트 킷][kit] 「작업 폴더 준비 지시문」 |
| 부록 A-2 | 51 | [Claude Code 사이트 제작 가이드](guides/claude-code-site-guide.md) | [프롬프트 킷][kit] 맨 위 「모든 지시문에 공통으로 지킬 것」 |
| 부록 A-3 | 51 | [움직임 넣기 가이드](guides/motion-guide.md) | 브라우저로 열어 보기 · 휴대폰 화면 보기 · 동작 줄이기 확인 |
| 부록 A-4 | 51 | [공개와 배포 가이드](guides/publish-deploy-guide.md) | 시크릿 창 · 휴대폰으로 공개 주소 확인 |
| 부록 A-5 | 52 | [룩앤필과 이미지 가이드](guides/lookfeel-image-guide.md) | 이미지 생성 AI · '생성 이미지' 표기 |

### Day 1 · 12/9 (수) — Part 1 나를 브랜드로 기획하기

오늘 언제 무엇을 하고, 오전 · 오후에 강사에게 무엇을 보내는지는 「[Day 1 오전 오후 작업 진행 가이드](day1-work-guide.md)」를 먼저 보세요.

| 교재 절 | 교재 쪽 | 온라인 가이드 | 함께 쓰는 자료 |
|---|---|---|---|
| 사전 과제 | 3 | [텍스트 이력서 작성 가이드](guides/text-resume-guide.md) | [텍스트 이력서 양식][resume-template] · [백유림 작성 예][resume-example] |
| 1.1 | 8 | [작업 폴더와 비공개 저장소 준비 가이드](guides/workspace-repo-setup-guide.md) | [워크시트][ws] 원본 · [프롬프트 킷][kit] 「작업 폴더 준비 지시문」 |
| 1.2 | 10 | — | 참고 사례 [PBJ Working](https://www.pbjworking.com/) |
| 1.3 | 11 | [텍스트 이력서 작성 가이드](guides/text-resume-guide.md) | [워크시트][ws] 「자기 이해 노트」 · [프롬프트 킷][kit] 「자기 이해 질문 지시문」 |
| 1.4 | 13 | — | [워크시트][ws] 「상품으로서의 나」 · [프롬프트 킷][kit] 「상품으로서의 나 점검 지시문」 |
| 1.5 | 14 | [슬로건과 근거자료 가이드](guides/slogan-evidence-guide.md) | [워크시트][ws] 「계층별 슬로건 표」 · [프롬프트 킷][kit] 「슬로건 후보 지시문」 |
| 1.6 | 17 | [슬로건과 근거자료 가이드](guides/slogan-evidence-guide.md) | [워크시트][ws] 「근거자료 연결표」 · [프롬프트 킷][kit] 「근거자료 연결 지시문」 |
| 1.7 | 22 | — | [워크시트][ws] 「청자와 관계 카드」 (지시문 없이 직접 씀, 짝 확인) |
| 1.8 | 23 | [순서와 시각화 전략 가이드](guides/order-visual-strategy-guide.md) | [워크시트][ws] 「순서와 시각화 전략표」 · [프롬프트 킷][kit] 「순서와 시각화 전략 점검 지시문」 |
| 1.9 | 25 | [작업 폴더와 비공개 저장소 준비 가이드](guides/workspace-repo-setup-guide.md) | [워크시트][ws] 「Day 1 뼈대 페이지」 · [프롬프트 킷][kit] 「뼈대 페이지 지시문」 · 나만의 DESIGN.md · 하루를 마칠 때 저장소에 올리기 |

수업 중 화면에 적은 예제와 설명은 「[개인 브랜딩 전방위 재료 및 슬로건 추출하기 가이드][class-notes]」에 판서 그대로 모아 두었습니다. 1.3절부터 1.7절까지 워크시트를 채우다 막히면 펼쳐 보세요.

| 순서 | 판서 | 함께 보면 좋은 절 |
|---|---|---|
| 01 | [이력서 초안 텍스트 작성하기 · 강한 일화로 셀프인터뷰 쿠셔닝하기][class-notes-01] — 지원할 회사의 팀과 채용 공고 속 일이 가진 업의 본질 보기, 포트폴리오를 수행한 작업의 "의미" 중심으로 정리하기, 내 언어로 정리한 생각을 "용어화" "개념화"하기, 약한 일화 다음에 "나라는 사람은 왜 이러는 걸까요?"를 묻고 더 강한 일화로 잇는 순서, 접근성이 높은 오프닝 고르기, 상대에게 꽂아 넣을 메시지 밖의 '나' 정보를 덜어 내는 기준 | 사전 과제 텍스트 이력서 · 1.3 「자기 이해 노트」 |
| 02 | [상품 서비스로서의 나 발굴하기 · 메인 슬로건 추출하기 워밍업 & 사전 브레인스토밍][class-notes-02] — 나를 만날 면접관 · 사수의 하루에서 나를 떠올리기, 내가 가장 큰 부가가치를 줄 집단과 잘 맞는 팀 분위기 그려 보기, 차별성은 일화 속 "내가" 한 다른 행동에서 나온다는 것, 외모 · 성격 · 태도 · 능력으로 내가 제공하는 가치 키워드 뽑기, 초년생(3년차까지) 메인 슬로건의 두 줄 구조 | 1.4 「상품으로서의 나」 · 1.5 「계층별 슬로건 표」 |
| 03 | [개인 브랜딩의 타게팅이 날카로워야 하는 이유][class-notes-03] — 뿌리는 스타일의 이력서와 타게팅이 명확한 이력서의 차이, "이미 날카로워져 있어야지만 메시지가 매력적이다" | 1.7 「청자와 관계 카드」 |
| 04 | [슬로건 뽑기 예시][class-notes-04] — 수강생 세 사람의 가치 키워드와 프로젝트를 함께 놓고 슬로건을 유도한 과정, 슬로건은 문장을 직접 뽑는 것이 아니라 의미 요소를 구성해서 유도한다는 것 | 1.5 「계층별 슬로건 표」 |

판서 기록은 중심 예제 백유림으로 실습한 저장소에 있습니다. 슬로건 예시는 의미 요소를 묶어 슬로건을 유도하는 과정을 보여 주는 본보기이지 정답이 아닙니다. 여러분의 키워드와 경험으로 다시 뽑아 보세요.

### Day 2 · 12/10 (목) — Part 2 브랜드 사이트를 만들며 시각화 강화하기

| 교재 절 | 교재 쪽 | 온라인 가이드 | 함께 쓰는 자료 |
|---|---|---|---|
| 2.1 | 28 | — | 어제의 산출물이 오늘 사이트의 어느 자리가 되는지 보기 |
| 2.2 | 29 | [Claude Code 사이트 제작 가이드](guides/claude-code-site-guide.md) | [워크시트][ws] 「사이트 첫 화면」 · [프롬프트 킷][kit] 「첫 화면 지시문」 |
| 2.3 | 30 | [룩앤필과 이미지 가이드](guides/lookfeel-image-guide.md) | [워크시트][ws] 「룩앤필 설정」 · [프롬프트 킷][kit] 「룩앤필 지시문」 |
| 2.4 | 33 | [룩앤필과 이미지 가이드](guides/lookfeel-image-guide.md) | [워크시트][ws] 「미디어 제작 목록」 · [프롬프트 킷][kit] 「이미지 넣기 지시문」 · 「근거자료 블록 지시문」 |
| 2.5 | 35 | [움직임 넣기 가이드](guides/motion-guide.md) | [워크시트][ws] 「세 가지 움직임」 · [프롬프트 킷][kit] 「미디어 재생 지시문」 |
| 2.6 | 37 | [움직임 넣기 가이드](guides/motion-guide.md) | [워크시트][ws] 「세 가지 움직임」 · [프롬프트 킷][kit] 「스크롤 진입 지시문」 · 「자세히 열기 지시문」 |
| 2.7 | 39 | [움직임 넣기 가이드](guides/motion-guide.md) | [워크시트][ws] 「동작 점검 기록」 · 짝 확인 · 하루를 마칠 때 저장소에 올리기 |

### Day 3 · 12/11 (금) — Part 3 공개하고 활동을 확장하기

| 교재 절 | 교재 쪽 | 온라인 가이드 | 함께 쓰는 자료 |
|---|---|---|---|
| 3.1 | 41 | — | 오늘의 순서 보기 |
| 3.2 | 42 | [공개와 배포 가이드](guides/publish-deploy-guide.md) | [워크시트][ws] 「CTA 문구」 · [프롬프트 킷][kit] 「CTA 지시문」 |
| 3.3 | 44 | [공개와 배포 가이드](guides/publish-deploy-guide.md) | [워크시트][ws] 「공개 확인 기록」 · [프롬프트 킷][kit] 「Vercel 배포 지시문」 |
| 3.4 | 45 | [콘텐츠 발행 가이드](guides/content-publishing-guide.md) | LinkedIn 게시물 예약 · 메일리 · LinkedIn 뉴스레터 · Substack의 가입과 예약 흐름 |
| 3.5 | 46 | [콘텐츠 발행 가이드](guides/content-publishing-guide.md) | [워크시트][ws] 「4주 운영 메모」 · [프롬프트 킷][kit] 「글감 후보 지시문」 |
| 3.6 | 47 | — | 공개 주소로 발표 · 하루를 마칠 때 저장소에 올리기 |

오늘 수업 중 화면에 적은 목표와 점검 기준은 「[브랜딩 사이트 시각화 재료 정리 상세 가이드][class-notes-d3-02]」를 비롯해 판서 그대로 모아 두었습니다. 시각화 전략에 따라 프로토타입을 만들기 전에 1.6절부터 1.8절까지 다시 점검할 때 펼쳐 보세요.

| 순서 | 판서 | 함께 보면 좋은 절 |
|---|---|---|
| 01 | [3일차 작업 개요][class-notes-d3-01] — 오전에는 짝 피드백 주고받기, 시각화 전략에 따라서 프로토타입 생성, 뼈대 사이트에 올라간 콘텐츠 다듬기 시작. 오후에는 배포(Vercel 가입), 개인 도메인 달기, 공개 게시물 섹션을 만들어 포스팅 · 뉴스레터를 내 이름으로 내보내기 | 3.1 오늘의 순서 · 3.3 「공개 확인 기록」 · 3.4 콘텐츠 발행 |
| 02 | [브랜딩 사이트 시각화 재료 정리 상세 가이드][class-notes-d3-02] — 1.6 맨 왼쪽 슬로건에 따른 근거가 충분한지, "내가 원하는 결과물에 '직결되는' 의사결정을 충분히 했는가?"를 grip-it 인터뷰로 점검하기(문항 수를 정하고, 관련 질문 · 사소한 질문은 묶어서), 1.7 청자와의 관계는 관계의 내부를 서술하는 것, 1.8 상단 섹션 인상을 타겟 또는 나의 아이덴티티 핵심 요소 1~2가지로 앵커링하고 대표 프로젝트 하나를 이해하기 쉽게 · 매력적으로 들리게 · 임팩트가 느껴지게 먼저 다듬기 | 1.6 「근거자료 연결표」 · 1.7 「청자와 관계 카드」 · 1.8 「순서와 시각화 전략표」 |

판서 아래에는 중심 예제 백유림의 저장소에서 같은 기준으로 해 본 결과를 표로 붙였습니다. 따라 할 정답이 아니라 본보기입니다. 여러분의 슬로건과 대표 프로젝트로 다시 점검해 보세요.

## 도움말

| 무엇 | 언제 |
|---|---|
| [막혔을 때 모음](help/stuck-guide.md) | 실습 중에 막혔을 때. 도구별로 모은 해결법과 자세한 가이드 링크 |
| [다른 AI 코딩 도구로 할 때 (OpenAI Codex · Cursor)](help/other-coding-tools.md) | Claude Code를 쓸 수 없거나 사용 한도를 다 썼을 때 |
| [Windows 사용자 메모](help/windows-notes.md) | Windows 노트북으로 실습할 때. 단축키 · 파일 · Node.js와 Vercel 실행 차이 |

## 수업 연락처

| 무엇 | 연락처 |
|---|---|
| 강사 GitHub 아이디 (비공개 저장소에 초대) | `wild-mental` |

수업 전 준비 중에 막힌 단계는 사전 안내의 체크리스트에 표시해 두고, 첫날 수업 시작 전에 현장에서 함께 해결합니다.

## 지켜 주세요

- 비공개 저장소 `personal-brand-site`는 끝까지 **Private**으로 두고 강사 GitHub 아이디 `wild-mental`만 초대합니다. 이력서와 워크시트가 들어 있습니다.
- 공개 주소에는 공개용 폴더 `public/`의 사이트 파일(`index.html` · `images/`)만 올립니다. 이력서 · 워크시트 · `DESIGN.md`는 넣지 않습니다(교재 3.3절).
- 사이트에는 텍스트 이력서 10번 「공개 범위 메모」에서 공개로 정한 것만 둡니다. 다른 사람의 얼굴 · 이름 · 말은 공개 허락을 받은 것만 씁니다.
- 이미지 생성 AI로 만든 이미지에는 '생성 이미지'라고 표기합니다. 실존 인물과 닮은 얼굴, 다른 회사의 로고, 실제로 없었던 일을 사실처럼 보이게 하는 장면은 만들지 않습니다(교재 부록 A-5).
- 중심 예제 백유림의 이력서와 사이트는 따라 할 본보기이지 정답이 아닙니다. 실습은 가급적 내 이름과 내 이력으로 합니다.

## 가이드 고침 이력

가이드를 고치면 여기에 날짜와 한 줄로 적습니다. 전에 본 가이드가 달라 보이면 여기부터 확인하세요.

| 날짜 | 바뀐 것 |
|---|---|
| 2026-11-22 | 자료실을 열었습니다. 교재 매칭표, 사전 안내, 온라인 가이드 9개, 도움말 3개(막혔을 때 모음 · 다른 AI 코딩 도구로 할 때 · Windows 사용자 메모), 워크시트 원본 · 텍스트 이력서 양식 · 백유림 작성 예, 프롬프트 킷을 올렸습니다 |
| 2026-11-30 | 지시문 전체 문장을 모은 자료의 이름을 「프롬프트 킷」으로 바꿨습니다. 교재의 「지시문 킷」과 같은 자료이고, 주소와 지시문 이름은 그대로입니다 |
| 2026-12-09 | 「[Day 1 오전 오후 작업 진행 가이드](day1-work-guide.md)」를 더했습니다. Day 1의 시각별 할 일, 오전 review-wild로 자기 객관화 문장 3가지 이상의 버전 보내기, 오후 히스토리 및 증거자료를 샅샅이 뒤져 홍보용 재료를 확보하기와 ask-wild로 전략적인 고민 보내기를 정리했습니다 |
| 2026-12-09 | Day 1 표 아래에 「[개인 브랜딩 전방위 재료 및 슬로건 추출하기 가이드][class-notes]」를 연결했습니다. 수업 중 판서 네 가지(이력서 초안과 일화 셀프인터뷰 쿠셔닝 · 상품 서비스로서의 나 발굴과 메인 슬로건 추출 워밍업 · 날카로운 타게팅 · 슬로건 뽑기 예시)를 절별로 안내합니다 |
| 2026-12-11 | Day 3 표 아래에 수업 중 판서 두 가지(3일차 작업 개요 · 「[브랜딩 사이트 시각화 재료 정리 상세 가이드][class-notes-d3-02]」)를 연결했습니다 |

[ws]: https://github.com/wild-mental/ax-wave-personal-brand-wildmental/blob/main/worksheet-template/worksheet.md
[ws-start]: https://github.com/wild-mental/ax-wave-personal-brand-wildmental/tree/main/worksheet-template
[resume-template]: https://github.com/wild-mental/ax-wave-personal-brand-wildmental/blob/main/worksheet-template/text-resume-template.md
[resume-example]: https://github.com/wild-mental/ax-wave-personal-brand-wildmental/blob/main/worksheet-template/baek-yurim-resume.md
[kit]: kits/claude-code-prompts.md
[class-notes]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/tree/main/class-notes
[class-notes-01]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/blob/main/class-notes/day1-01-anecdote-self-interview-cushioning.md
[class-notes-02]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/blob/main/class-notes/day1-02-main-slogan-warmup-brainstorm.md
[class-notes-03]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/blob/main/class-notes/day1-03-afternoon-opening-sharp-targeting.md
[class-notes-04]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/blob/main/class-notes/day1-04-slogan-extraction-cases.md
[class-notes-d3-01]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/blob/main/class-notes/day3-01-day3-work-overview.md
[class-notes-d3-02]: https://github.com/wild-mental/ax-wave-personal-brand-site-demo/blob/main/class-notes/day3-02-visual-materials-detail-guide.md
