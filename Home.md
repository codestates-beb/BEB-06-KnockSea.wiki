# BEB-06-KnockSea

![knocksea-banner](https://user-images.githubusercontent.com/108772055/197935964-c735a623-84ce-47a4-b0c8-34ea1fcb9448.png)

### 🔍 About

---

> KNOCKSEA는 NFT를 발행, 수집 및 거래할 수 있는 이더리움 기반 NFT 마켓플레이스입니다. 
KNOCKSEA is an ethereum-based NFT marketplace where anyone can create, collect and trade NFT easily.
> 

### 🔍 Feature

---

- 누구나 쉽게 NFT를 발행할 수 있습니다.
    
    CREATE your own NFT easily on KNOCKSEA.
    

- 수집한 NFT를 한눈에 확인할 수 있습니다.
    
    SEE NFTs that you collected at a glance on KNOCKSEA.
    

- 보유한 NFT를 자유롭게 사고 팔 수 있습니다.
    
    TRADE your NFT on KNOCKSEA.
    

### 🔍 Stacks

---

| Frontend | Smart Contract | Backend |
| --- | --- | --- |
| React | Solidity | Node.js |
| IPFS |  | Express |
|  |  | mongoDB |
|  |  | Mongoose |
|  |  | AWS S3 |


![image](https://user-images.githubusercontent.com/108772055/197940024-fbb519da-9361-4201-93eb-365c5104ce5f.png)

## Bare minimum requirements

---

- **NavigatorBar**
    - 웹페이지 로고
    - NFT 검색 버튼
    - 지갑 연결 버튼
    - 마이페이지 접속 아이콘
- **메인 페이지(랜딩 페이지)**
    - NFT 리스트
- **NFT explorer**
    - 테마별 NFT 리스트 로딩
- **NFT 상세 페이지(거래 페이지)**
    - NFT 이미지, 이름, 소유자, 상세설명 (기본)
    - 구입/판매 버튼
    - Transfer 버튼
- **마이 페이지**
    - 유저의 기본 정보(지갑주소)
    - 보유한 NFT 리스트
    - 발행한 NFT 리스트
    - 지갑 연결 해제 버튼
- **NFT 민팅 페이지**
    - 제목, 내용 칸 / 작성 버튼
    - 사진 삽입 칸

## Recommended

---

- **푸터 생성**
    - 팀 정보 및 깃헙페이지, 저작권 표시 등
- **Not Found 페이지**
    - 잘못된 요청에 해당 페이지를 로드
- **Loading Spinner**
    - 로딩이 길어지는 경우 로딩 페이지 로드
- **HTTPS 설정**


### 🔍 프로젝트 wireframe

---

**메인 페이지**

![KnockSea (0)](https://user-images.githubusercontent.com/108772055/197938176-6e581c12-2a9d-41fa-91e2-a7ea8422ed5e.png)

**마이페이지**

![KnockSea (1)](https://user-images.githubusercontent.com/108772055/197938165-9f8274f4-5a12-4213-a579-a2dd8c975a97.png)

**상세페이지**

![KnockSea (2)](https://user-images.githubusercontent.com/108772055/197938172-36f4b3cb-5492-446c-85e4-8d16ab1de16c.png)

**민팅페이지**

![KnockSea (3)](https://user-images.githubusercontent.com/108772055/197938174-bd2d288a-3aa9-4f6a-be11-0458ff41684c.png)

### 🔍 Team

---

- **배운식**
    - Position: Front-end, Smart Contract
    - Stack: React, Solidity
    - Contributions
        - Front
            - NavigationBar 구현
            - MainPage 구현
        - Smart Contract
            - 지갑 연결 기능 구현
- **안요한**
    - Position: Front-end, Smart Contract
    - Stack: React, Solidity
    - Contributions
        - Front
            - MyPage 구현
            - 상세 페이지 구현
        - Smart Contract
            - nft 구매, 판매 가능한 ERC721 smart contract 작성
            - IPFS를 이용한 민팅 기능 구현
- **이현종**
    - Position: Full Stack, Smart Contract
    - Stack: Node.js, React, Solidity
    - Contributions
        - Front
            - ExplorePage DB 연결
        - Back
            - 서버 사이드(All)
            - DB 스키마 작성
            - 백엔드 auth 기능(사용자 세션 쿠키 사용 / 로그인됐을 때 로그인 안됐을 때 권한 분리 ), 로그인 로그아웃 구현
- **임진선**
    - Position: Front-end, Smart Contract
    - Stack: React, Solidity
    - Contributions
        - Basic
            - 프로젝트 전체적인 흐름 및 태스크 관리
            - 깃 관리
        - Front
            - 상세페이지 - 구매 버튼, 판매 버튼 등 구현
            - 민팅페이지 구현
        - Smart Contract
            - IPFS를 이용한 민팅 기능 구현
