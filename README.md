# TimeBudget

[프로젝트 목록](https://github.com/woozz-517)

**가용시간 기반 자동 일정 배치 프로그램**

할 일의 예상 작업시간과 마감일을 입력하면 고정 일정, 평일·주말 가용시간, 제외 날짜를 반영해 작업을 날짜별로 나눠 배치하는 WinForms 일정 관리 프로그램입니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.08.10 ~ 2026.08.21 |
| 인원 | 5명 |
| 내 역할 | 자동배치 계산, 배치 미리보기·저장, 홈·달력 갱신 연동 |
| 언어 | C# (.NET 8, Windows Forms) |
| DB | MySQL 8.0 (MySqlConnector) |
| 개발 환경 | Visual Studio 2022, Git·GitHub |

![홈 화면](docs/images/home-calendar.png)

## 주요 기능

- **일정 관리**: 자동 일정(예상 작업시간·마감일)과 고정 일정(날짜·시간 지정)을 등록·수정·취소합니다.
- **홈·달력**: 월간 달력, 선택한 날짜의 시간대별 일정, 오늘 일정 요약, 공휴일을 표시합니다.
- **가용시간 설정**: 평일·주말 가용시간과 일정을 넣지 않을 제외 날짜를 30분 단위로 설정합니다.
- **카테고리**: 기본 카테고리(개인·업무)와 사용자 정의 카테고리의 색상을 관리합니다.
- **자동 배치**: 배치 결과를 미리보기로 확인하고, 저장하면 홈·달력에 반영됩니다. 완료 시간을 입력하면 남은 작업만 다시 배치합니다.

![자동 배치 화면](docs/images/auto-allocation.png)

## 담당 부분: 자동 배치

`Form → Service → Calculator → Repository` 구조로 나누어 화면은 Service만 호출하고, 계산기(`ScheduleAllocationCalculator`)는 DB에 접근하지 않고 계산만 하도록 만들었습니다.

1. **남은 작업시간과 실제 가용시간 계산**
   예상 작업시간에서 완료한 시간을 뺀 남은 시간을 구하고, 가용시간에서 고정 일정·지난 시간·제외 날짜를 뺀 실제 빈 구간을 날짜별로 계산합니다. (최대 366일)
2. **날짜별 권장량 분배**
   남은 작업시간을 날짜 수가 아니라 날짜별 실제 가용시간 비율로 나누고 30분 단위로 올립니다. 마감일까지 쓸 수 있는 시간이 적은 일정의 권장량을 먼저 확보합니다.
3. **남은 시간 추가 배치와 빈 구간 채우기**
   남은 가용시간에는 마감일과 우선순위 순서로 작업을 더 넣습니다. 같은 일정은 최대한 이어지는 시간에 배치하고, 빈 구간 조합 탐색은 최대 8,192개 상태로 제한해 화면이 멈추지 않게 했습니다.
4. **결과 표시**
   날짜별 배치 결과와 함께 배치하지 못한 시간, 마감 위험을 표시합니다.
5. **안전한 저장**
   미리보기 이후 일정이나 가용시간이 바뀌었거나 시작 시각이 이미 지났으면 저장하지 않고 다시 계산하도록 안내합니다. 기존 예정 배정 삭제와 새 배정 추가는 하나의 트랜잭션으로 처리합니다.

| 자동 배치 순서도 | 프로그램 순서도 |
| --- | --- |
| ![자동 배치 순서도](docs/images/auto-allocation-flow.png) | ![프로그램 순서도](docs/images/program-flow.png) |

## 폴더 구조

```text
TimeBudget/
├── TimeBudget.sln
├── SQL/                      # DB 생성·마이그레이션 스크립트
└── TimeBudget/
    ├── Forms/                # 화면 (WinForms)
    ├── Ui/                   # 공통 화면 스타일
    ├── Service/              # 기능 처리, 자동 배치 계산기
    ├── Repositories/         # MySQL 조회·저장
    ├── Models/  Dtos/        # 데이터 모델
    ├── Data/                 # DB 연결
    └── dbsettings.example.json
```

## 실행 방법

### 1. 데이터베이스 준비

MySQL 8.0에서 아래 스크립트를 순서대로 실행합니다.

```text
SQL/01_create_database.sql   # timebudget_db 생성
SQL/02_create_tables.sql     # 테이블과 기본 데이터 생성
```

`03`~`05`는 이전 버전 DB를 쓰던 경우에만 실행하는 마이그레이션 스크립트입니다.

### 2. 연결 문자열 설정

`TimeBudget/dbsettings.example.json`을 참고해 아래 중 한 가지 방법으로 연결 정보를 지정합니다. 실제 비밀번호가 들어간 파일은 저장소에 올리지 않습니다.

1. 환경 변수 `TIMEBUDGET_DB_CONNECTION_STRING`
2. 환경 변수 `TIMEBUDGET_DBSETTINGS_PATH`가 가리키는 JSON 파일
3. `%LocalAppData%\TimeBudget\dbsettings.json`

### 3. 실행

Visual Studio 2022에서 `TimeBudget.sln`을 열어 실행하거나 아래 명령을 사용합니다.

```powershell
dotnet run --project .\TimeBudget\TimeBudget.csproj
```
