# MSGA_Studio <br> 
<div align="right">
  <b><a href="#for-english-users-">For English users</a></b>
</div>

> *Make Starcraft Great Again — 당신의 유즈맵에 MSG를 더해 보세요.* <br>

**MSGA Studio로 스타크래프트: 리마스터의 한계를 뛰어넘는 나만의 게임을 만들어보세요.** <br><br>

MSGA Studio는 스타크래프트: 리마스터 유즈맵을 한 편의 독립 게임처럼 제작·테스트·패키징할 수 있는 MSGA 엔진 전용 개발 도구입니다. <br>
사이드뷰(2D 횡스크롤), 쿼터뷰 RPG, 탑뷰 액션 등 기존 스타크래프트에서는 불가능했던 화면 연출과 UI, 커스텀 사운드를 하나의 scx 맵 파일로 묶어 배포할 수 있습니다. <br><br>


**1\. 어떤 맵을 만들 수 있나요?** <br>

맵의 로직은 여전히 eudplib(EUD 트리거)로 작성하며, 그래픽·사운드·입력 연출은 Lua 스크립트와 커스텀 에셋으로 구현합니다. 제작 방향에 따라 두 가지 형태의 맵을 만들 수 있습니다.<br><br>

**호환 맵 (기존 스타 유저 + MSGA 유저 공방 호환)** <br>
기존 스타크래프트 유닛 로직과 트리거를 유지하면서, MSGA 사용자에게만 커스텀 스킨·스킬 이펙트·전용 UI·광원·날씨 효과를 추가로 제공합니다.<br>
기존 EUD 트리거를 호환되게 조금만 손보면 MSGA 미설치 유저와도 데이터 불일치(디싱크) 없이 같은 방에서 플레이할 수 있습니다.<br><br>

**MSGA 전용 맵 (완전한 새로운 장르 구현)** <br>
스타 유닛을 전혀 사용하지 않고, 순수 EUD 로직과 MSGA 그래픽·오디오만으로 동작하는 맵을 제작할 수 있습니다.<br>
2D 횡스크롤 액션, 탑뷰 슈팅/오픈월드, 탄막·뱀서라이크 등 사실상 독립 게임 수준의 구현이 가능합니다.<br>

<sub> **MSGA Save/Load는 로컬 베이스이며, 블리자드의 클라우드 서버에 동기화됩니다. 플레이어의 배틀태그를 기반으로 작동됩니다.** </sub> <br><br>


**2\. 주요 기능** <br>

**scx 패키징** <br>
이미지, 오디오, 루아 스크립트 등 커스텀 리소스를 공개키 기반으로 암호화하여 eudplib으로 컴파일된 scx 파일 안에 깔끔하게 패키징합니다. <br>
패키징된 맵은 별도의 외부 에셋 폴더 배포 없이 배틀넷에서 그대로 공유할 수 있으며, 타인이 맵 파일에서 원본 스크립트와 에셋을 쉽게 추출하지 못하도록 보호합니다.<br><br>

**playtest, 호출 로그 기반 디버깅** <br>
스타크래프트를 매번 실행하지 않고, playtest 환경에서 화면 출력과 입력, 루아 스크립트 동작을 빠르게 검증할 수 있습니다. <br>
스타크래프트 플레이 중 기록된 MSGA 함수 호출 로그를 불러와 playtest에서 그대로 재현하며 MSGA 관련 오류를 디버깅할 수 있습니다. <br><br>

**AI 에이전트 친화적 파이프라인** <br>
AI 코딩 에이전트를 활용한 맵 제작 자동화에도 최적화되어 있습니다. <br> 맵 제작에 AI 에이전트를 적극적으로 사용하는 것을 추천드립니다. <br><br>


**3\. 사용법** <br>

1. Release 페이지에 들어가 최신 버전의 MSGA Studio를 다운로드합니다.<br>
2. 컴파일된 scx 파일과 작성한 Lua 스크립트, 에셋을 준비합니다.<br>
3. playtest로 화면·입력 및 스크립트 동작을 검증합니다.<br>
4. MSGA Studio로 scx 파일에 패키징을 하면 끝입니다.<br>



## For English users <br>

> *Make Starcraft Great Again — Add some MSG to your UMS.* <br>

**Build custom games that break past the limits of StarCraft: Remastered with MSGA Studio.** <br><br>

MSGA Studio is the dedicated development kit (SDK) for the MSGA engine, allowing you to create, test, and package StarCraft: Remastered UMS maps like standalone games. <br>
Bundle visuals, custom UI, and custom audio—such as side-view (2D side-scrolling), quarter-view RPG, and top-down action—into a single scx map file and distribute it, going far beyond what was previously possible in StarCraft. <br><br>

**1\. What Can You Build?** <br>

Map logic is still written with eudplib (EUD triggers), while graphics, audio, and input presentation are implemented using Lua scripts and custom assets. Depending on your goals, you can build two types of maps: <br><br>

**Compatible Maps (Playable with both standard StarCraft and MSGA users in public lobbies)** <br>
Keep standard StarCraft unit logic and triggers intact while providing custom skins, skill effects, dedicated UI, lighting, and weather effects exclusively for MSGA users. <br>
With minor adjustments to keep your existing EUD triggers compatible, players without MSGA can play together in the same lobby with zero data mismatch (desync). <br><br>

**MSGA-Only Maps (Completely new genres)** <br>
Create maps that use no StarCraft units at all, running purely on EUD logic combined with MSGA graphics and audio. <br>
Build 2D side-scrolling action, top-down shooters/open-world games, bullet hell, Vampire-Survivors-like games, and more—essentially at the level of standalone indie games. <br>

<sub>**MSGA Save/Load is stored locally and synced to Blizzard's cloud servers. It is tied to the player's BattleTag.** </sub> <br><br>


**2\. Key Features** <br>

**scx Packaging** <br>
Encrypts custom resources such as images, audio, and Lua scripts using public-key encryption and neatly packages them inside an scx file compiled with eudplib. <br>
Packaged maps can be shared directly on Battle.net without distributing separate external asset folders, while protecting your original scripts and assets from being easily extracted from the map file. <br><br>

**playtest & Call-Log Debugging** <br>
Quickly verify rendering output, inputs, and Lua script behavior in the playtest environment without having to launch StarCraft every time. <br>
Load MSGA function call logs recorded during StarCraft gameplay and replay them directly in playtest to debug MSGA-related errors. <br><br>

**AI Agent-Friendly Pipeline** <br>
Also optimized for automated map creation workflows using AI coding agents. We highly recommend actively using AI agents when creating your maps.<br><br>


**3\. Usage** <br>

1. Go to the Releases page and download the latest version of MSGA Studio.<br>
2. Prepare your compiled scx file along with your Lua scripts and assets.<br>
3. Verify visuals, inputs, and script behavior using playtest.<br>
4. Package everything into the scx file with MSGA Studio, and you're done.<br>
