# CAE 자동화 시스템 구현 계획

## 프로젝트 개요

**목표**: 3D CATIA 형상 기반 HyperMesh 전처리 및 Abaqus 해석 자동화/최적화 시스템 구현

**파이프라인**: `CATIA → HyperMesh → Abaqus`

---

## 프로젝트 구조

```
agent_hm/
├── CLAUDE.md                    # 프로젝트 가이드
├── README.md                    # 프로젝트 설명
├── docs/                        # 문서
│   ├── IMPLEMENTATION_PLAN.md   # 구현 계획 (현재 문서)
│   └── 복잡 형상 Abaqus 해석 파이프라인 구현.docx
│
├── Scripts/                     # 핵심 스크립트
│   ├── tcl/                     # HyperMesh Tcl 모듈
│   │   ├── hm_import.tcl        # 형상 가져오기 및 메타데이터 처리
│   │   ├── hm_mesh.tcl          # BatchMesher 메쉬 생성
│   │   ├── hm_bc.tcl            # 경계 조건 및 하중 세트 생성
│   │   ├── hm_morph.tcl         # HyperMorph 형상 최적화
│   │   ├── hm_export.tcl        # Abaqus .inp 파일 내보내기
│   │   └── utils/               # 유틸리티 함수
│   │       ├── naming.tcl       # 명명 규칙 파서
│   │       ├── metadata.tcl     # 메타데이터 처리
│   │       └── validation.tcl   # 메쉬 품질 검증
│   │
│   └── python/                  # Abaqus Python 모듈
│       ├── abq_run.py           # 작업 실행 및 에러 핸들링
│       ├── abq_post.py          # ODB 결과 추출
│       ├── abq_monitor.py       # 해석 모니터링
│       └── utils/               # 유틸리티 함수
│           ├── error_parser.py  # 에러 메시지 파싱
│           ├── odb_extractor.py # ODB 데이터 추출
│           └── file_manager.py  # 파일 관리
│
├── Config/                      # 설정 파일
│   ├── ct_reader.ini            # CATIA Reader 설정
│   ├── mesh_params/             # 메쉬 파라미터
│   │   ├── solid.param          # 솔리드 메쉬 파라미터
│   │   ├── shell.param          # 쉘 메쉬 파라미터
│   │   └── criteria.criteria    # 메쉬 품질 기준
│   └── material_library.json    # 재질 라이브러리
│
├── Controller/                  # 마스터 컨트롤러
│   ├── main_controller.py       # 메인 오케스트레이터
│   ├── workflow_manager.py      # 워크플로우 관리
│   └── logger.py                # 로깅 시스템
│
└── Workspace/                   # 작업 공간 (gitignore)
    └── Optimization_Loop_vXX/
        └── Run_XXXX/
            ├── input.catpart
            ├── mesh.hm
            ├── analysis.inp
            ├── analysis.odb
            └── result_summary.json
```

---

## Phase 1: HyperMesh Tcl 모듈 개발

### 1.1 hm_import.tcl - CATIA 형상 가져오기

**핵심 기능**:
- `*feinputwithdata2` 명령어를 통한 CATIA 파일 가져오기
- `ct_reader.ini` 설정 적용 (`@AttributesAsMetadata="on"`)
- 어셈블리 구조 보존 (`*feinputpreserveincludefiles`)
- Publication 정보를 통한 의미론적 매핑

**주요 구현 사항**:
```tcl
# 의사 코드
proc import_catia {filepath} {
    # 1. ct_reader.ini 설정 로드
    # 2. *feinputwithdata2로 파일 가져오기
    # 3. 메타데이터 추출 (재질, 두께)
    # 4. Publication 기반 엔티티 매핑
    # 5. 컴포넌트 명명 규칙에 따른 분류
}
```

**산출물**:
- [ ] `hm_import.tcl` 메인 스크립트
- [ ] `metadata.tcl` 메타데이터 처리 유틸리티
- [ ] `naming.tcl` 명명 규칙 파서 (`_SOL_`, `_SHL_` 등)

---

### 1.2 hm_mesh.tcl - BatchMesher 메쉬 생성

**핵심 기능**:
- BatchMesher 기반 자동 메쉬 생성
- 컴포넌트 특성별 파라미터 파일 적용
- 형상 정제 (Defeaturing) 자동화
- 와셔(Washer) 자동 생성

**주요 구현 사항**:
```tcl
# 의사 코드
proc generate_mesh {component_list} {
    # 1. 컴포넌트 분류 (solid/shell)
    # 2. 적절한 .param, .criteria 파일 선택
    # 3. *feature_detect로 미세 형상 탐지
    # 4. *defeaturing으로 불필요 형상 제거
    # 5. *autowasher로 볼트 구멍 와셔 생성
    # 6. BatchMesher 실행
    # 7. 메쉬 품질 검증
}
```

**산출물**:
- [ ] `hm_mesh.tcl` 메인 스크립트
- [ ] `solid.param` 솔리드 메쉬 파라미터
- [ ] `shell.param` 쉘 메쉬 파라미터
- [ ] `criteria.criteria` 품질 기준 파일
- [ ] `validation.tcl` 품질 검증 유틸리티

---

### 1.3 hm_bc.tcl - 경계 조건 및 하중 생성

**핵심 기능**:
- Publication 이름 기반 노드/요소 세트 자동 생성
- 근접성 기반 접촉(Contact) 조건 정의
- 볼트/용접 연결 (RBE2, CONNECTOR) 자동화
- 재질 및 물성 자동 할당

**주요 구현 사항**:
```tcl
# 의사 코드
proc create_boundary_conditions {} {
    # 1. Publication 이름 패턴 검색 (Hardpoint_*, Weldpoint_*)
    # 2. 노드 세트(NSET) 생성
    # 3. *createmark proximity로 접촉면 탐지
    # 4. Contact Pair 생성
    # 5. 재질 라이브러리에서 물성 매핑
    # 6. Property 카드 생성 및 할당
}
```

**산출물**:
- [ ] `hm_bc.tcl` 메인 스크립트
- [ ] `material_library.json` 재질 데이터베이스

---

### 1.4 hm_morph.tcl - HyperMorph 형상 최적화

**핵심 기능**:
- 모핑 볼륨(Morph Volume) 자동 생성
- 핸들 제어 및 Shape 저장
- 메쉬 품질 기반 형상 검증
- 최적화 변수 매핑

**주요 구현 사항**:
```tcl
# 의사 코드
proc setup_morphing {target_region} {
    # 1. *morphvolumeenclose로 볼륨 생성
    # 2. *morphvolumesplit으로 격자 분할
    # 3. *morphvolumeregister로 노드 등록
    # 4. *morphhandlepertxyz로 핸들 이동
    # 5. *save_shape로 Shape 저장
    # 6. Jacobian 검사로 품질 검증
}
```

**산출물**:
- [ ] `hm_morph.tcl` 메인 스크립트

---

### 1.5 hm_export.tcl - Abaqus 내보내기

**핵심 기능**:
- `*feoutputwithdata`로 .inp 파일 생성
- Part/Instance 구조 유지
- 세트(NSET, ELSET) 이름 일관성 검증

**산출물**:
- [ ] `hm_export.tcl` 메인 스크립트

---

## Phase 2: Abaqus Python 모듈 개발

### 2.1 abq_run.py - 작업 실행 및 제어

**핵심 기능**:
- 배치 모드 작업 제출 (`abaqus job=... interactive`)
- 비동기 모니터링 (`.lck`, `.sta` 파일 감시)
- 타임아웃 처리

**주요 구현 사항**:
```python
# 의사 코드
class AbaqusJobRunner:
    def submit_job(self, inp_file, timeout=3600):
        # 1. 작업 디렉토리 설정
        # 2. abaqus job 명령 실행
        # 3. .lck 파일 모니터링
        # 4. 타임아웃 처리
        pass

    def wait_for_completion(self, job_name):
        # .sta 파일 파싱으로 진행률 확인
        pass
```

**산출물**:
- [ ] `abq_run.py` 메인 스크립트
- [ ] `abq_monitor.py` 모니터링 모듈

---

### 2.2 abq_post.py - 결과 추출

**핵심 기능**:
- `odbAccess` 모듈로 ODB 파일 접근
- 지정된 세트 기반 데이터 추출
- 최대/최소/평균값 계산
- JSON/CSV 결과 파일 생성

**주요 구현 사항**:
```python
# 의사 코드
class ODBExtractor:
    def extract_results(self, odb_path, target_sets):
        # 1. ODB 파일 열기 (readOnly=True)
        # 2. 타겟 세트 접근
        # 3. 필드 출력 (U, S, MISES 등) 추출
        # 4. 통계값 계산
        # 5. result_summary.json 저장
        pass
```

**산출물**:
- [ ] `abq_post.py` 메인 스크립트
- [ ] `odb_extractor.py` ODB 데이터 추출 유틸리티

---

### 2.3 error_parser.py - 에러 핸들링

**핵심 기능**:
- `.msg` 파일 실시간 파싱
- 에러 키워드 탐지 및 분류
- 자가 치유(Self-Healing) 액션 트리거

**에러 패턴**:
| 에러 키워드 | 의미 | 대응 액션 |
|------------|------|----------|
| `TIME INCREMENT REQUIRED IS LESS THAN MINIMUM` | 수렴 실패 | 시간 증분 조정, 재해석 |
| `EXCESSIVE DISTORTION` | 요소 왜곡 | 해당 영역 리메쉬 피드백 |
| `LICENSE NOT AVAILABLE` | 라이선스 부족 | 대기 후 재시도 |

**산출물**:
- [ ] `error_parser.py` 에러 파싱 모듈

---

## Phase 3: 마스터 컨트롤러 개발

### 3.1 main_controller.py - 오케스트레이터

**핵심 기능**:
- 전체 파이프라인 순차 실행
- 각 단계 성공/실패 검증
- 자가 치유 루프 구현
- 로깅 및 진행 상황 보고

**워크플로우**:
```
1. CATIA 파일 입력
   ↓
2. HyperMesh Import (hm_import.tcl)
   ↓
3. Mesh Generation (hm_mesh.tcl)
   ↓
4. Boundary Conditions (hm_bc.tcl)
   ↓
5. [Optional] Morphing Setup (hm_morph.tcl)
   ↓
6. Export to .inp (hm_export.tcl)
   ↓
7. Abaqus Run (abq_run.py)
   ↓ ← 에러 발생 시 피드백 루프
8. Result Extraction (abq_post.py)
   ↓
9. 결과 저장 및 보고
```

**산출물**:
- [ ] `main_controller.py` 메인 오케스트레이터
- [ ] `workflow_manager.py` 워크플로우 관리
- [ ] `logger.py` 로깅 시스템

---

## Phase 4: 설정 파일 및 유틸리티

### 4.1 ct_reader.ini - CATIA Reader 설정

```ini
# 핵심 설정
@AttributesAsMetadata="on"
@UnitSystem="SI"
@ImportPublications="on"
```

### 4.2 material_library.json - 재질 라이브러리

```json
{
  "STEEL_HighStr": {
    "density": 7850,
    "youngs_modulus": 210000,
    "poissons_ratio": 0.3
  },
  "ALUMINUM_6061": {
    "density": 2700,
    "youngs_modulus": 68900,
    "poissons_ratio": 0.33
  }
}
```

**산출물**:
- [ ] `ct_reader.ini`
- [ ] `material_library.json`
- [ ] 메쉬 파라미터 파일들

---

## 실행 방법

### HyperMesh 배치 실행
```bash
hmbatch -tcl Scripts/tcl/main_process.tcl
```

### Abaqus 실행
```bash
abaqus job=analysis interactive
# 또는
abaqus python Scripts/python/abq_run.py
```

### 전체 파이프라인 실행
```bash
python Controller/main_controller.py --input model.catpart --output ./results
```

---

## 구현 우선순위

| 우선순위 | 모듈 | 설명 |
|---------|------|------|
| 1 | `hm_import.tcl` | 데이터 입력의 기반 |
| 2 | `hm_mesh.tcl` | 메쉬 생성 핵심 |
| 3 | `hm_bc.tcl` | 해석 조건 설정 |
| 4 | `hm_export.tcl` | Abaqus 연동 |
| 5 | `abq_run.py` | 해석 실행 |
| 6 | `abq_post.py` | 결과 추출 |
| 7 | `error_parser.py` | 에러 핸들링 |
| 8 | `hm_morph.tcl` | 형상 최적화 |
| 9 | `main_controller.py` | 통합 제어 |

---

## 참고사항

- 모든 스크립트는 헤드리스(Headless) 배치 모드로 실행 가능해야 함
- 형상 ID가 아닌 이름(Name) 기반 데이터 처리로 설계 변경에 강건성 확보
- 각 모듈은 독립적으로 테스트 가능하도록 모듈화
- 로깅을 통해 디버깅 및 추적 가능하도록 구현
