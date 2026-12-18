<h1 align="center">📅 TimeBudget</h1>

<p align="center"><strong>가용시간과 마감일을 반영하는 일정 자동 배치</strong></p>

<p align="center"><img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET%208-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="WinForms" src="https://img.shields.io/badge/WinForms-186499?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-336884?style=flat&amp;logo=mysql&amp;logoColor=white"></p>

<p align="center">2026.08.10 – 08.21 · 5인 팀 · v1.1 · 자동 배치 계산과 저장</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">검증</a> · <a href="#run">실행</a></p>

마감이 같은 작업도 날짜마다 쓸 수 있는 시간은 다릅니다. TimeBudget은 고정 일정과 제외 날짜를 빼고 남은 시간에 작업을 나눠 넣습니다. 사용자는 **배치된 시간과 마감까지 끝내지 못할 분량**을 미리 확인하고 저장할 수 있습니다.

<a name="demo"></a>

## 🎬 시연

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/auto-allocation.png"><img src="docs/images/auto-allocation.png" alt="가용시간 설정과 자동 배치 미리보기" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/home-calendar.png"><img src="docs/images/home-calendar.png" alt="저장한 작업을 확인하는 월간 달력" width="100%"></a></td>
</tr>
<tr><td align="center">가용시간 설정과 자동 배치 미리보기</td><td align="center">저장한 작업을 확인하는 월간 달력</td></tr>
</table>

예를 들어 남은 작업이 3시간이고 마감 전 빈 시간이 오늘 1시간, 내일 1시간뿐이라면 최대 2시간을 배치할 수 있습니다. 남은 1시간은 미배정으로 표시해 사용자가 작업량이나 마감일을 조정할 수 있게 합니다.

<a name="role"></a>

## 👨‍💻 담당 업무

- [자동 배치 계산기](TimeBudget/Service/ScheduleAllocationCalculator.cs)를 화면과 DB에서 분리했습니다. 완료한 분량과 보존할 배정을 반영해 남은 작업을 날짜별로 계산합니다.
- [배치 서비스](TimeBudget/Service/ScheduleAllocationService.cs)에서 미리보기와 저장을 연결하고, 저장한 결과를 홈과 달력에 반영했습니다.
- [배정 저장소](TimeBudget/Repositories/DailyAllocationRepository.cs)에서 기존 예정 배정 삭제와 새 배정 추가를 한 트랜잭션으로 묶었습니다.

<a name="history"></a>

### 🔗 팀 저장소 개발 이력

팀 개발 계정 [woozz517](https://github.com/woozz517) · [병합된 PR 전체 보기](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pulls?q=is%3Apr+is%3Amerged+author%3Awoozz517)

| 변경 내용 | 작성한 커밋 | 병합된 PR |
| --- | --- | --- |
| 일일 권장량에 따른 자동 배치 계산과 연체 일정 안내 | [`a13bb7a`](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/commit/a13bb7a7f73befd466b812b196f0acbbf4b26b8e) | [PR #20](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pull/20) |
| 미리보기 화면 연결과 저장 후 결과 갱신 | [`2bbc80a`](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/commit/2bbc80a9ccbdd185c96fd6398f7c026385d6ea75) | [PR #26](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pull/26) |
| 고정 일정 목록 전달과 저장 전 변경 확인 | [`18eacf7`](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/commit/18eacf7b604909e6c48153f8544d1b3391012440) · [`a5f51bf`](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/commit/a5f51bfd145f8f61f186661b0a997345bbc18815) | [PR #26](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pull/26) |

<a name="design"></a>

## ⚙️ 설계와 문제 해결

### 빈 시간에 작업을 넣는 순서

1. **가용시간 계산** — 평일·주말 설정에서 이미 지난 시간, 고정 일정, 제외 날짜를 빼고 날짜별 빈 구간을 만듭니다.
2. **작업량 분배** — 마감까지 쓸 수 있는 시간이 적은 작업과 우선순위를 고려해 일일 목표량을 정합니다.
3. **연속 구간 우선 배치** — 같은 작업은 가능한 한 이어서 배치합니다. 한 구간에 들어가지 않으면 30분 단위와 마지막 잔여분으로 나눠 다시 시도합니다.
4. **결과 확인** — 배정 시간, 미배정 시간과 마감 위험을 미리보기에 표시합니다.

<details>
<summary>자동 배치 흐름도와 프로그램 전체 흐름 보기</summary>

![자동 배치 계산 흐름](docs/images/auto-allocation-flow.png)

[프로그램 전체 흐름도](docs/images/program-flow.png)

</details>

### 빈 구간이 많아지면 계산이 길어지는 문제

먼저 큰 작업부터 배치 후 남는 시간이 가장 작은 구간에 넣습니다. 이 방식으로 배치하지 못하면 앞선 선택을 바꿔 가며 조합을 다시 찾습니다. 화면이 오래 멈추는 일을 줄이기 위해 **한 번의 추가 탐색을 최대 8,192개 상태로 제한**했습니다. [탐색 구현](TimeBudget/Service/ScheduleAllocationCalculator.cs#L596-L635)

한도 안에서 답을 찾지 못하면 가능한 조합이 남아 있을 수 있습니다. 이때는 배치 불가로 단정하지 않고 작업을 나누거나 기간을 줄여 다시 계산하도록 안내합니다.

### 미리보기와 저장 사이에 일정이 바뀌면

저장 시점에 현재 자료로 배치를 다시 계산합니다. 미리보기와 달라졌거나 첫 배정 시작 시각이 이미 지났다면 저장을 중단합니다. 사용자가 확인한 내용과 실제 달력에 들어가는 내용이 달라지지 않도록 한 처리입니다. [저장 직전 검사](TimeBudget/Service/ScheduleAllocationService.cs#L278-L328)

<a name="checks"></a>

## 🧪 검증과 한계

### v1.1 자동 배치 계산기

월요일과 화요일에 각각 19시부터 20시까지 작업할 수 있도록 설정했습니다. 두 날의 시간을 30분씩 네 구간으로 나누고, 각 구간을 비워 두거나 고정 일정으로 채웠습니다. **고정 일정 16가지 조합 × 작업량 6가지**(30분부터 180분까지 30분 간격)를 [자동 배치 계산기](TimeBudget/Service/ScheduleAllocationCalculator.cs)에 입력했습니다.

| 확인 항목 | 96가지 조합의 결과 |
| --- | ---: |
| 배정 시간 = 작업량과 가용 시간 중 작은 값 | 96/96 |
| 배정 시간 + 미배정 시간 = 작업량 | 96/96 |
| 고정 일정과 겹치거나 같은 시간에 중복 배정 | 0건 |

아래는 180분짜리 작업 하나를 화요일까지 마쳐야 할 때의 결과입니다. 각 조건은 기본 설정에 하나씩 적용했습니다.

| 입력 조건 | 새로 배정한 시간 | 미배정 시간 |
| --- | ---: | ---: |
| 기본 조건 | 120분 | 60분 |
| 월요일을 배치 대상에서 제외 | 60분 | 120분 |
| 월요일 19시부터 고정 일정 30분 추가 | 90분 | 90분 |
| 두 날 모두 고정 일정으로 채움 | 0분 | 180분 |
| 작업 중 60분을 이미 완료 | 120분 | 0분 |

96개 조합은 단일 작업을 대상으로 계산기만 실행한 결과입니다. 날짜 제외와 완료 시간 반영은 별도로 확인했습니다.

<details>
<summary>화면과 DB 저장 동작을 확인하는 절차</summary>

| 확인 조건 | 기대 결과 |
| --- | --- |
| 미리보기 후 고정 일정을 추가해 배치 결과가 달라짐 | 저장을 멈추고 새 미리보기를 요청함 |
| 첫 배정 시작 시각을 넘긴 뒤 저장 | 지난 시각의 배정을 그대로 저장하지 않음 |
| 변경 없이 저장 | 홈과 달력에서 같은 배정을 조회할 수 있음 |

</details>

### 🗂️ 코드 구성

| 경로 | 기술과 용도 |
| --- | --- |
| [Forms](TimeBudget/Forms/) · [Ui](TimeBudget/Ui/) | C# WinForms 입력 화면, 미리보기와 달력 |
| [Service](TimeBudget/Service/) | 가용시간 계산, 일정 배치와 저장 전 검증 |
| [Repositories](TimeBudget/Repositories/) · [SQL](SQL/) | MySQL 8 조회·저장과 스키마 구성 |

<a name="run"></a>

## 🚀 실행 방법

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
