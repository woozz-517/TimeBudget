<h1 align="center">📅 TimeBudget</h1>

<p align="center"><strong>가용시간과 마감일을 반영하는 일정 자동 배치</strong></p>

<p align="center"><img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET%208-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="WinForms" src="https://img.shields.io/badge/WinForms-186499?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-336884?style=flat&amp;logo=mysql&amp;logoColor=white"></p>

<p align="center">2026.08.10 – 08.21 · 5인 팀 · v1.1 · 자동 배치 계산과 저장</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">배치 예시</a> · <a href="#run">실행</a></p>

화요일까지 마쳐야 할 작업이 3시간인데 월요일과 화요일 저녁에 한 시간씩만 비어 있다면, 한 시간은 일정표에 넣을 수 없습니다. TimeBudget은 고정 일정과 마감일을 반영해 작업을 배치하고 **마감까지 끝내기 어려운 분량**을 미리 보여줍니다.

<a name="demo"></a>

## 🎬 시연

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/auto-allocation.png"><img src="docs/images/auto-allocation.png" alt="가용시간 설정과 자동 배치 미리보기" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/home-calendar.png"><img src="docs/images/home-calendar.png" alt="저장한 작업을 확인하는 월간 달력" width="100%"></a></td>
</tr>
<tr><td align="center">가용시간 설정과 자동 배치 미리보기</td><td align="center">저장한 작업을 확인하는 월간 달력</td></tr>
</table>

왼쪽에서 날짜별 배정 시간과 미배정 시간을 확인하고 저장하면 오른쪽 달력에 배정된 작업이 표시됩니다.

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

### 미리보기를 열어 둔 사이에 고정 일정이 생기면

미리보기에서 비어 있던 시간에 약속이 생길 수 있습니다. [저장 직전](TimeBudget/Service/ScheduleAllocationService.cs#L278-L328)에 최신 일정으로 다시 계산해 미리보기와 비교합니다. 고정 일정이나 배정 결과가 바뀌었거나 첫 배정 시각이 지났다면 저장을 중단하고 새 미리보기를 요청합니다.

### 빈 시간은 충분한데 마지막 작업이 들어가지 않는 경우

오전 9시부터 오후 2시까지 작업할 수 있는 날에 11시부터 30분간 고정 일정을 넣었습니다. 남은 시간은 4시간 30분으로, 90분짜리 작업 하나와 60분짜리 작업 세 개를 마치기에 딱 맞습니다.

긴 작업부터 배치할 때는 작업을 넣고 남는 시간이 가장 짧은 구간을 먼저 고릅니다. 이 방식대로 90분 작업을 오전 9시에 시작하면, 60분 작업 두 개를 배치한 뒤 두 구간에 30분씩 남습니다. 합치면 한 시간이지만 마지막 60분 작업을 한 번에 넣을 수 없습니다.

이럴 때는 [앞선 선택을 되돌려 다른 조합을 찾습니다](TimeBudget/Service/ScheduleAllocationCalculator.cs#L596-L635). 그래도 한 작업을 이어서 배치하기 어려울 때 [설정한 시간 단위로 작업을 나눕니다](TimeBudget/Service/ScheduleAllocationCalculator.cs#L536-L563).

<details>
<summary>자동 배치 흐름도와 프로그램 전체 흐름 보기</summary>

![자동 배치 계산 흐름](docs/images/auto-allocation-flow.png)

[프로그램 전체 흐름도](docs/images/program-flow.png)

</details>

<a name="checks"></a>

## 🧪 v1.1 계산기로 확인한 배치 예시

계산기는 **90분 작업을 11시 30분에 배치**했습니다. 이렇게 하면 네 작업을 각각 한 구간에 배치할 수 있습니다.

| 빈 구간 | 첫 선택을 유지한 경우 | 계산기가 찾은 배치 |
| --- | --- | --- |
| 09:00–11:00 | 90분 작업 후 30분 남음 | 60분 + 60분 |
| 11:30–14:00 | 60분 작업 두 개 후 30분 남음 | 90분 + 60분 |

<details>
<summary>마감까지 시간이 부족한 경우</summary>

월요일과 화요일에 각각 19시부터 20시까지 시간을 비워 두고, 화요일까지 마쳐야 하는 180분 작업을 입력했습니다. 각 조건은 기본 설정에 하나씩 적용했습니다.

| 입력 조건 | 새로 배정한 시간 | 미배정 시간 |
| --- | ---: | ---: |
| 기본 조건 | 120분 | 60분 |
| 월요일 19시부터 고정 일정 30분 추가 | 90분 | 90분 |
| 월요일을 배치 대상에서 제외 | 60분 | 120분 |
| 작업 중 60분을 이미 완료 | 120분 | 0분 |

두 예시 모두 화면과 DB를 연결하지 않고 계산기만 실행해 확인했습니다.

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
