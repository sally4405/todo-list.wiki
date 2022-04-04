## 브랜치 구조
```bash=
.
└── team-08
   └── dev
        ├── dev-BE
        │     ├── feature-
        │     └── feature-
        └── dev-ios
              ├── feature-
              └── feature-
```

- `team-08` upstream에서 rebase 받기만 하는 브랜치 (금요일에만 사용)
- `dev` 클래스별 코드 합쳐서 에러 확인 후 main(team-08) 브랜치로 PR
- `dev-class` dev로 보낼 때 리뷰 받기
- `feature` 기능 개발 후 클래스 브랜치로 pr 혹은 merge (팀원끼리 리뷰)

## 작업 방식
### 코어타임
> 줌에서 항상 응답 가능한 상태로 있기
- 10시~12시
- 3시~6시
### 클래스별 작업 방식
- iOS
  - 나눌 수 있는 로직이 나오기 전까지는 페어 프로그래밍 위주로 진행 예정
- BE
  - 페어 프로그래밍으로 진행

## commit message
```
[#issue] feat: title

- content
```