# TimeBudget

**가용시간 기반 일정 자동 배치**

5인 팀 · C# .NET 8, Windows Forms, MySQL 8

[프로젝트 목록](https://github.com/woozz-517) · [내 담당](#내-담당) · [설계와 검증](#설계와-검증)

## 시연

![평일·주말 가용시간과 배치 결과를 확인하는 TimeBudget 자동 배치 화면](docs/images/auto-allocation.png)

예상 작업시간과 마감일을 입력하면, 고정 일정과 제외 날짜를 반영해 작업을 날짜별로 배치합니다. 미리보기에서 배치 결과와 남은 작업시간을 확인합니다.

[월간 달력 화면](docs/images/home-calendar.png) · [자동 배치 흐름도](docs/images/auto-allocation-flow.png)

## 내 담당

- **자동 배치 계산**을 담당했습니다. 완료한 시간을 반영해 남은 작업량을 계산하고, 날짜별 가용시간과 마감일에 따라 분배합니다. [계산기](TimeBudget/Service/ScheduleAllocationCalculator.cs)
- **미리보기, 저장, 달력 갱신**을 연결했습니다. 화면에서 확인한 배정이 저장된 뒤 홈과 달력에 반영됩니다. [배치 서비스](TimeBudget/Service/ScheduleAllocationService.cs)

## 설계와 검증

### 가용시간을 기준으로 분배

고정 일정, 이미 지난 시간, 제외 날짜를 빼고 남은 시간을 30분 단위로 계산합니다. 날짜별 가용시간에 비례해 작업을 분배하고, 마감까지 여유가 적은 일정과 우선순위가 높은 작업을 고려합니다. 빈 구간 조합 탐색은 최대 8,192개 상태로 제한합니다.

### 미리보기와 저장 사이의 변경 검증

저장 직전에 일정·가용시간이 바뀌었는지와 시작 시각이 지났는지 확인합니다. 변경이 있으면 다시 계산하도록 안내합니다. 기존 예정 배정 삭제와 새 배정 저장은 하나의 MySQL 트랜잭션에서 처리합니다. [저장 구현](TimeBudget/Repositories/DailyAllocationRepository.cs)

## 실행 방법

### 1. 데이터베이스 준비

MySQL 8.0에서 아래 스크립트를 순서대로 실행합니다.

```text
SQL/01_create_database.sql   # timebudget_db 생성
SQL/02_create_tables.sql     # 테이블과 기본 데이터 생성
```

`03`~`05`는 이전 버전 DB를 쓰던 경우에만 실행하는 마이그레이션 스크립트입니다.

### 2. 연결 문자열 설정

`TimeBudget/dbsettings.example.json`을 참고해 아래 중 한 가지 방법으로 연결 정보를 지정합니다.

1. 환경 변수 `TIMEBUDGET_DB_CONNECTION_STRING`
2. 환경 변수 `TIMEBUDGET_DBSETTINGS_PATH`가 가리키는 JSON 파일
3. `%LocalAppData%\TimeBudget\dbsettings.json`

### 3. 실행

Visual Studio 2022에서 `TimeBudget.sln`을 열어 실행하거나 아래 명령을 사용합니다.

```powershell
dotnet run --project .\TimeBudget\TimeBudget.csproj
```
