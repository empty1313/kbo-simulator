# ENUM 리스트

- 현재 테이블 명세에서 `ENUM` 타입으로 잡힌 데이터와, `테이블 리스트.md`에서 사실상 ENUM처럼 써야 하는 값을 러프하게 정리한다.
- 실시간 상태값은 제외한다.

## 1. 현재 명세서상 ENUM 컬럼

| 문서                  | 테이블              | 컬럼                | ENUM 그룹                  |
| ------------------- | ---------------- | ----------------- | ------------------------ |
| `캐릭터 정보 테이블 명세서.md` | `character_list` | `position_type`   | `POSITION_TYPE`          |
| `캐릭터 정보 테이블 명세서.md` | `character_list` | `position_detail` | `POSITION_DETAIL`        |
| `캐릭터 정보 테이블 명세서.md` | `character_list` | `batting_hand`    | `BATTING_HAND`           |
| `캐릭터 정보 테이블 명세서.md` | `character_list` | `throwing_hand`   | `THROWING_HAND`          |
| `팀 데이터 테이블 명세서.md`  | `roster_list`    | `position`        | `POSITION_TYPE`          |
| `팀 데이터 테이블 명세서.md`  | `lineup_list`    | `position`        | `POSITION_TYPE`          |
| `팀 데이터 테이블 명세서.md`  | `lineup_list`    | `position_detail` | `LINEUP_POSITION_DETAIL` |

## 2. 포지션 관련 ENUM

### POSITION_TYPE

캐릭터 대표 역할, 로스터 역할, 라인업 역할에 공통 사용한다.

| 값         | 한글명 | 사용처                                                                            |
| --------- | --- | ------------------------------------------------------------------------------ |
| `PITCHER` | 투수  | `character_list.position_type`, `roster_list.position`, `lineup_list.position` |
| `CATCHER` | 포수  | `character_list.position_type`, `roster_list.position`, `lineup_list.position` |
| `BATTER`  | 타자  | `character_list.position_type`, `roster_list.position`, `lineup_list.position` |

### POSITION_DETAIL

캐릭터의 세부 포지션이다.

| 값 | 한글명 | 비고 |
|---|---|---|
| `STARTING_PITCHER` | 선발 투수 | 투수 세부 포지션 |
| `RELIEF_PITCHER` | 중계 투수 | 투수 세부 포지션 |
| `CLOSER` | 마무리 투수 | 투수 세부 포지션 |
| `FIRST_BASE` | 1루수 | 야수 세부 포지션 |
| `SECOND_BASE` | 2루수 | 야수 세부 포지션 |
| `THIRD_BASE` | 3루수 | 야수 세부 포지션 |
| `SHORTSTOP` | 유격수 | 야수 세부 포지션 |
| `LEFT_FIELD` | 좌익수 | 야수 세부 포지션 |
| `CENTER_FIELD` | 중견수 | 야수 세부 포지션 |
| `RIGHT_FIELD` | 우익수 | 야수 세부 포지션 |
| `DESIGNATED_HITTER` | 지명타자 | 타순 전용 |

### LINEUP_POSITION_DETAIL

경기 내 실제 배치용 상세 포지션이다.

| 값 | 한글명 | 비고 |
|---|---|---|
| `FIRST_BASE` | 1루수 | 담당 수비수 매칭 참조 |
| `SECOND_BASE` | 2루수 | 담당 수비수 매칭 참조 |
| `THIRD_BASE` | 3루수 | 담당 수비수 매칭 참조 |
| `SHORTSTOP` | 유격수 | 담당 수비수 매칭 참조 |
| `LEFT_FIELD` | 좌익수 | 담당 수비수 매칭 참조 |
| `CENTER_FIELD` | 중견수 | 담당 수비수 매칭 참조 |
| `RIGHT_FIELD` | 우익수 | 담당 수비수 매칭 참조 |
| `DESIGNATED_HITTER` | 지명타자 | 수비 매칭 대상 아님 |


## 3. 손 ENUM

### BATTING_HAND

| 값 | 한글명 |
|---|---|
| `RIGHT` | 우타 |
| `LEFT` | 좌타 |
| `SWITCH` | 스위치 |

### THROWING_HAND

| 값 | 한글명 |
|---|---|
| `RIGHT` | 우투 |
| `LEFT` | 좌투 |

## 4. 선택지 관련 ENUM 후보

`테이블 리스트.md`의 선택지 리스트에서 사용할 값이다.

### J_LEVEL

| 값 | 의미 | 비고 |
|---|---|---|
| `J1` | 포수 액션 | 유저 선택 |
| `J2` | 투수 선택 | 유저 선택 |
| `J3` | 타자 행동 선택 | 유저 선택 |
| `PITCH_RECEIVING` | 투구 포구 판정 | 자동 후속 판정. 선택지용으로는 보통 미사용 |
| `J4` | 포구 판정 | 자동 판정 |
| `J5` | 송구/진루 판정 | 자동 판정 |

### ACTION_TARGET_POSITION

| 값         | 한글명 |
| --------- | --- |
| `CATCHER` | 포수  |
| `PITCHER` | 투수  |
| `BATTER`  | 타자  |

### ACTION_CODE

코드명은 임시값이다.

| 값 | UI 텍스트 | 주체 |
|---|---|---|
| `CATCHER_PITCH_TYPE_LEAD` | 구종 리드 | 포수 |
| `CATCHER_COURSE_LEAD` | 코스 리드 | 포수 |
| `CATCHER_STABLE_RECEIVE` | 안정 수신 | 포수 |
| `CATCHER_MOUND_VISIT` | 마운드 방문 | 포수 |
| `PITCH_FOUR_SEAM` | 포심 패스트볼 | 투수 |
| `PITCH_TWO_SEAM` | 투심 패스트볼 | 투수 |
| `PITCH_CUTTER` | 커터 | 투수 |
| `PITCH_SLIDER` | 슬라이더 | 투수 |
| `PITCH_CURVEBALL` | 커브 | 투수 |
| `PITCH_CHANGEUP` | 체인지업 | 투수 |
| `PITCH_SPLITTER` | 스플리터 | 투수 |
| `PITCH_FORKBALL` | 포크볼 | 투수 |
| `BATTER_TAKE` | 루킹 | 타자 |
| `BATTER_CONTACT` | 컨택 | 타자 |
| `BATTER_POWER_SWING` | 강공 | 타자 |

### RESOURCE_TYPE

| 값 | 의미 |
|---|---|
| `NONE` | 소모 없음 |
| `STAMINA` | 체력 소모 |
| `MENTAL` | 멘탈 소모 |

### USE_LIMIT_TYPE

| 값 | 의미 | 예시 |
|---|---|---|
| `NONE` | 사용 제한 없음 | 일반 선택지 |
| `PER_GAME_COUNT` | 경기당 횟수 제한 | 마운드 방문 경기당 2회 |

## 5. 선택지 효과 관련 ENUM 후보

### EFFECT_JUDGMENT_CONTEXT

선택지 효과가 어느 판정에 적용되는지 구분한다.

| 값                         | 의미          |
| ------------------------- | ----------- |
| `PITCH_BATTER_PRIMARY`    | 투구-타자 1차 판정 |
| `PITCH_EFFECT_APPLY`      | 구종 효과 적용    |
| `SWING_CONTACT`           | 스윙 결과 판정    |
| `PITCH_RECEIVING`         | 투구 포구 판정    |
| `WILD_PITCH_CHECK`        | 폭투 판정       |
| `PASSED_BALL_CHECK`       | 포일 판정       |
| `BATTED_BALL_GENERATE`    | 타구 정보 산출    |
| `FIELDING_PRIMARY`        | 타구 포구 판정    |
| `THROW_RUNNER_RESOLUTION` | 송구/진루 판정    |
| `PITCHER_STATE`           | 투수 상태 처리    |

### EFFECT_TARGET

보정이 실제로 전달될 하위 판정/함수 대상이다.

| 값                              | 의미          | 사용 예       |
| ------------------------------ | ----------- | ---------- |
| `PITCH_TYPE_EFFECT`            | 선택 구종 효과    | 구종 리드      |
| `ZONE_RESULT`                  | 볼/스트라이크성    | 코스 리드      |
| `WILD_PITCH_RATE`              | 폭투 가능성      | 안정 수신      |
| `PASSED_BALL_RATE`             | 포일 가능성      | 안정 수신      |
| `PITCHER_MENTAL_RECOVERY`      | 투수 멘탈 회복    | 마운드 방문     |
| `PITCHER_MENTAL_DAMAGE_REDUCE` | 투수 멘탈 하락 완화 | 마운드 방문     |
| `CONTACT_RATE`                 | 컨택 가능성      | 선구안/구종 효과  |
| `BATTED_BALL_POWER`            | 타구 세기       | 구종 효과      |
| `BATTED_BALL_DISTANCE`         | 타구 거리       | 구종 효과      |
| `BATTED_BALL_ANGLE_WEIGHT`     | 타구 각도 분포    | 구종 각도분포 보정 |

### EFFECT_METHOD

| 값 | 의미 |
|---|---|
| `ADD` | 가산 |
| `MULTIPLY` | 곱연산 |
| `FIXED` | 고정값 지정 |
| `LIMIT` | 상한/하한 제한 |
| `WEIGHT` | 확률분포 가중치 |

## 6. 구종 ENUM

### PITCH_TYPE

| 값 | 한글명 | 비고 |
|---|---|---|
| `FOUR_SEAM` | 포심 패스트볼 | 초기 8종 |
| `TWO_SEAM` | 투심 패스트볼 | 초기 8종 |
| `CUTTER` | 커터 | 초기 8종 |
| `SLIDER` | 슬라이더 | 초기 8종 |
| `CURVEBALL` | 커브 | 초기 8종 |
| `CHANGEUP` | 체인지업 | 초기 8종 |
| `SPLITTER` | 스플리터 | 초기 8종 |
| `FORKBALL` | 포크볼 | 초기 8종, 세부 조정 후순위 |

## 7. 타구 관련 ENUM

### BATTED_BALL_ANGLE_LEVEL

| 값 | 한글명 |
|---|---|
| `0` | 극저각 |
| `1` | 낮은 타구각 |
| `2` | 직선성 타구각 |
| `3` | 상승 타구각 |
| `4` | 과도한 고각 |

### BATTED_BALL_DISTANCE_LEVEL

| 값 | 한글명 |
|---|---|
| `1` | 짧은 거리 |
| `2` | 단타권 거리 |
| `3` | 장타권 거리 |
| `4` | 홈런권 거리 |

### BATTED_BALL_POWER_LEVEL

| 값 | 한글명 |
|---|---|
| `1` | 약한 타구 |
| `2` | 보통 타구 |
| `3` | 강한 타구 |
| `4` | 매우 강한 타구 |

### BATTED_BALL_DIRECTION

| 값 | 한글명 | 비고 |
|---|---|---|
| `LEFT_FOUL` | 좌측 파울 | 파울 라인 너머 |
| `LEFT` | 좌측 | 3루선/좌익수 방향 |
| `LEFT_CENTER` | 좌중간 | 유격수-중견수/좌익수-중견수 사이 |
| `CENTER` | 중앙 | 투수/2루/중견수 방향 |
| `RIGHT_CENTER` | 우중간 | 2루수-중견수/우익수-중견수 사이 |
| `RIGHT` | 우측 | 1루선/우익수 방향 |
| `RIGHT_FOUL` | 우측 파울 | 파울 라인 너머 |

### BATTED_BALL_QUALITY

| 값 | 한글명 | 비고 |
|---|---|---|
| `FOUL` | 파울 | 수비 판정 없음 |
| `FOUL_FLY` | 파울 플라이 | 포구 판정 대상 |
| `WEAK_GROUNDER` | 약한 땅볼 |  |
| `GROUNDER` | 땅볼 |  |
| `HARD_GROUNDER` | 강한 땅볼 |  |
| `HOT_SHOT_GROUNDER` | 강습 땅볼 |  |
| `INFIELD_FLY` | 내야 뜬공 | 팝플라이 포함 |
| `SHALLOW_FLY` | 얕은 뜬공 |  |
| `FLY_BALL` | 뜬공 |  |
| `DEEP_FLY` | 깊은 뜬공 |  |
| `SHORT_LINE_DRIVE` | 짧은 라인드라이브 |  |
| `LINE_DRIVE` | 라인드라이브 |  |
| `HARD_LINE_DRIVE` | 강한 라인드라이브 |  |
| `EXTRA_BASE_LINE_DRIVE` | 장타성 라인드라이브 |  |
| `EXTRA_BASE_HIT_BALL` | 장타성 타구 |  |
| `NEAR_HOME_RUN_BALL` | 홈런성 타구 |  |
| `HOME_RUN` | 홈런 | 수비 판정 없음 |

### DEFENSE_DIFFICULTY_LEVEL

| 값 | 한글명 |
|---|---|
| `0` | 수비 판정 없음 |
| `1` | 쉬운 처리 |
| `2` | 일반 처리 |
| `3` | 어려운 처리 |
| `4` | 호수비급 처리 |

### FIELDING_POSITION

담당 수비수 테이블의 결과값으로 사용한다.

| 값 | 한글명 | 매칭 기준 |
|---|---|---|
| `NONE` | 없음 | 수비수 매칭 없음 |
| `PITCHER` | 투수 | `lineup_list.position = PITCHER` |
| `CATCHER` | 포수 | `lineup_list.position = CATCHER` |
| `FIRST_BASE` | 1루수 | `lineup_list.position_detail = FIRST_BASE` |
| `SECOND_BASE` | 2루수 | `lineup_list.position_detail = SECOND_BASE` |
| `THIRD_BASE` | 3루수 | `lineup_list.position_detail = THIRD_BASE` |
| `SHORTSTOP` | 유격수 | `lineup_list.position_detail = SHORTSTOP` |
| `LEFT_FIELD` | 좌익수 | `lineup_list.position_detail = LEFT_FIELD` |
| `CENTER_FIELD` | 중견수 | `lineup_list.position_detail = CENTER_FIELD` |
| `RIGHT_FIELD` | 우익수 | `lineup_list.position_detail = RIGHT_FIELD` |

## 8. 투구 포구 실패 관련 ENUM 후보

현재 `테이블 리스트.md`에는 직접 테이블이 없지만, 투구 포구 실패 후 분기에서 참조할 수 있는 값이다.

### PITCH_RECEIVING_RESULT

| 값 | 한글명 | 비고 |
|---|---|---|
| `NORMAL_RECEIVE` | 정상 포구 | 후속 주자 후보 없음 |
| `SIDE_MISS` | 옆으로 빠진 공 | 추가 진루 후보 |
| `BACK_MISS` | 뒤로 크게 빠진 공 | 추가 진루 후보, 홈 진루 후보 |

### PITCH_RECEIVING_FAIL_TYPE

| 값 | 한글명 | 비고 |
|---|---|---|
| `WILD_PITCH` | 폭투 | 폭투 판정 성공 시 |
| `PASSED_BALL` | 포일 | 폭투가 아니고 포일 판정 성공 시 |

## 9. 선구안 정보 관련 ENUM 후보

현재 정적 테이블로 확정된 것은 아니지만, 선구안 정보 표시를 테이블화할 경우 필요하다.

### ZONE_HINT

| 값 | 한글명 |
|---|---|
| `BALL_LIKE` | 볼성 |
| `STRIKE_LIKE` | 스트라이크성 |
| `BORDERLINE` | 경계성 |

### TRAJECTORY_EXPECTATION_HINT

| 값 | 한글명 |
|---|---|
| `TRAJECTORY_READABLE` | 궤적 예상 가능 |
| `TRAJECTORY_HARD_TO_READ` | 궤적 예상 어려움 |
| `UNCLEAR` | 판단 어려움 |

### HINT_RELIABILITY

| 값 | 한글명 |
|---|---|
| `LOW` | 낮음 |
| `MID` | 중간 |
| `HIGH` | 높음 |

## 10. 현재 검토 필요 사항

| 항목                                                              | 검토 내용                                              |
| --------------------------------------------------------------- | -------------------------------------------------- |
| `character_list.position_detail`과 `lineup_list.position_detail` | 같은 ENUM을 쓸지, 커마용/경기배치용으로 분리할지 결정 필요                |
| `lineup_list.position_detail` NULL 여부                           | 타자만 기입이면 `NULL = Y`가 자연스럽고, 전원 필수면 투수/포수 상세값 추가 필요 |
| `ACTION_CODE` 코드명                                               | 현재 문서는 한글 선택지 중심이므로 내부 코드명은 구현 전 확정 필요             |
| `EFFECT_TARGET`                                                 | 실제 함수/하위 판정명이 확정되면 값 고정 필요                         |
| 선구안 정보 ENUM                                                     | 테이블화하지 않고 함수 내부 상수로 처리할 수도 있음                      |
| 투구 포구 실패 ENUM                                                   | 별도 테이블로 관리할지, 결과 코드 상수로 처리할지 결정 필요                 |
