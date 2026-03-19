---
name: hwpx-master
description: "한글(HWPX) 문서 생성/읽기/편집/자동채우기 통합 스킬. .hwpx 파일, 한글 문서, Hancom, OWPML, 보고서 양식 자동 작성 관련 요청 시 사용."
---

# HWPX 마스터 스킬 — 레퍼런스 복원 우선(XML-first) 통합 워크플로우

한글(Hancom Office)의 HWPX 파일을 XML 직접 작성 중심으로 생성, 편집, 읽기, 자동채우기할 수 있는 통합 스킬.
HWPX는 ZIP 기반 XML 컨테이너(OWPML 표준)이다. python-hwpx API의 서식 버그를 완전히 우회하며 세밀한 서식 제어가 가능하다.

---

## 기본 동작 모드 (필수): 첨부 HWPX 분석 → 고유 XML 복원(99% 근접) → 요청 반영 재작성

사용자가 `.hwpx`를 첨부한 경우, 이 스킬은 아래 순서를 기본값으로 따른다.

1. **레퍼런스 확보**: 첨부된 HWPX를 기준 문서로 사용
2. **심층 분석/추출**: `analyze_template.py`로 `header.xml`, `section0.xml` 추출
3. **구조 복원**: header 스타일 ID/표 구조/셀 병합/여백/문단 흐름을 최대한 동일하게 유지
4. **요청 반영 재작성**: 사용자가 요구한 텍스트/데이터만 교체하고 구조는 보존
5. **빌드/검증**: `build_hwpx.py` + `validate.py`로 결과 산출 및 무결성 확인
6. **쪽수 가드(필수)**: `page_guard.py`로 레퍼런스 대비 페이지 드리프트 위험 검사

### 99% 근접 복원 기준 (실무 체크리스트)

- `charPrIDRef`, `paraPrIDRef`, `borderFillIDRef` 참조 체계 동일
- 표의 `rowCnt`, `colCnt`, `colSpan`, `rowSpan`, `cellSz`, `cellMargin` 동일
- 문단 순서, 문단 수, 주요 빈 줄/구획 위치 동일
- 페이지/여백/섹션(secPr) 동일
- 변경은 사용자 요청 범위(본문 텍스트, 값, 항목명 등)로 제한

### 쪽수 동일(100%) 필수 기준

- 사용자가 레퍼런스를 제공한 경우 결과 문서의 최종 쪽수는 레퍼런스와 동일해야 한다
- 쪽수가 늘어날 가능성이 보이면 먼저 텍스트를 압축/요약해서 기존 레이아웃에 맞춘다
- 사용자 명시 요청 없이 `hp:p`, `hp:tbl`, `rowCnt`, `colCnt`, `pageBreak`, `secPr`를 변경하지 않는다
- `validate.py` 통과만으로 완료 처리하지 않는다. 반드시 `page_guard.py`도 통과해야 한다
- `page_guard.py` 실패 시 결과를 완료로 제출하지 않고, 원인(길이 과다/구조 변경)을 수정 후 재빌드한다

### 기본 실행 명령 (첨부 레퍼런스가 있을 때)

```bash
source "$VENV"

# 1) 레퍼런스 분석 + XML 추출
python3 "$SKILL_DIR/scripts/analyze_template.py" reference.hwpx \
  --extract-header /tmp/ref_header.xml \
  --extract-section /tmp/ref_section.xml

# 2) /tmp/ref_section.xml을 복제해 /tmp/new_section0.xml 작성
#    (구조 유지, 텍스트/데이터만 요청에 맞게 수정)

# 3) 복원 빌드
python3 "$SKILL_DIR/scripts/build_hwpx.py" \
  --header /tmp/ref_header.xml \
  --section /tmp/new_section0.xml \
  --output result.hwpx

# 4) 검증
python3 "$SKILL_DIR/scripts/validate.py" result.hwpx

# 5) 쪽수 드리프트 가드 (필수)
python3 "$SKILL_DIR/scripts/page_guard.py" \
  --reference reference.hwpx \
  --output result.hwpx
```

---

## 자동채우기 모드 (autofill): 양식 첨부 → 주제 입력 → 내용 자동 작성

사용자가 HWPX 양식을 첨부하고 주제(또는 내용)를 입력한 경우 적용.

### 흐름

1. **양식 분석**: 첨부된 HWPX를 ZIP으로 압축 해제하여 XML 구조 파악
2. **페이지별 구조 분류**: section0.xml의 문단/표/섹션 구조를 페이지 단위로 분석
3. **텍스트 슬롯 식별**: 실제 내용을 채워야 할 `<hp:t>` 위치 파악
4. **내용 생성 및 채우기**: 사용자가 입력한 주제에 맞게 각 슬롯에 텍스트 작성
5. **빌드/검증**: `build_hwpx.py` + `validate.py` + `page_guard.py`

### 자동채우기 시 준수 원칙

- 양식의 표 구조(행/열/병합) 변경 금지
- 기존 폰트/크기/스타일(charPrIDRef, paraPrIDRef) 유지
- 빈 슬롯이 있는 경우 적절한 내용으로 채우되 레이아웃 초과 금지
- 텍스트가 셀 크기를 초과할 경우 요약하여 맞춤

---

## 환경 설정

```bash
# SKILL_DIR는 이 SKILL.md가 위치한 디렉토리의 절대 경로로 설정
SKILL_DIR="$(cd "$(dirname "$0")/.." && pwd)"

# Python 가상환경 (프로젝트에 맞게 설정, lxml 패키지 필요)
VENV="<프로젝트>/.venv/bin/activate"
```

모든 Python 실행 시:
```bash
source "$VENV"
```

---

## 디렉토리 구조

```
.claude/skills/hwpx/
├── SKILL.md                              # 이 파일
├── scripts/
│   ├── office/
│   │   ├── unpack.py                     # HWPX → 디렉토리 (XML pretty-print)
│   │   └── pack.py                       # 디렉토리 → HWPX
│   ├── build_hwpx.py                     # 템플릿 + XML → .hwpx 조립 (핵심)
│   ├── analyze_template.py               # HWPX 심층 분석 (레퍼런스 기반 생성용)
│   ├── validate.py                       # HWPX 구조 검증
│   ├── page_guard.py                     # 레퍼런스 대비 페이지 드리프트 위험 검사
│   └── text_extract.py                   # 텍스트 추출
├── templates/
│   ├── base/                             # 베이스 템플릿
│   ├── gonmun/                           # 공문 오버레이
│   ├── report/                           # 보고서 오버레이
│   ├── report_summary/                   # 보고서 요약(1페이지) 오버레이 ★신규
│   ├── minutes/                          # 회의록 오버레이
│   └── proposal/                         # 제안서/사업개요 오버레이
└── references/
    └── hwpx-format.md                    # OWPML XML 요소 레퍼런스
```

---

## 워크플로우 1: XML-first 문서 생성 (레퍼런스 파일이 없을 때)

### 흐름

1. **템플릿 선택** (base/gonmun/report/report_summary/minutes/proposal)
2. **section0.xml 작성** (본문 내용)
3. **(선택) header.xml 수정** (새 스타일 추가 필요 시)
4. **build_hwpx.py로 빌드**
5. **validate.py로 검증**

> 원칙: 사용자가 레퍼런스 HWPX를 제공한 경우에는 상단의 "기본 동작 모드"를 우선 사용한다.

### 기본 사용법

```bash
source "$VENV"

# 빈 문서 (base 템플릿)
python3 "$SKILL_DIR/scripts/build_hwpx.py" --output result.hwpx

# 템플릿 사용
python3 "$SKILL_DIR/scripts/build_hwpx.py" --template gonmun --output result.hwpx
python3 "$SKILL_DIR/scripts/build_hwpx.py" --template report --output result.hwpx
python3 "$SKILL_DIR/scripts/build_hwpx.py" --template report_summary --output result.hwpx

# 커스텀 section0.xml 오버라이드
python3 "$SKILL_DIR/scripts/build_hwpx.py" --template report --section my_section0.xml --output result.hwpx

# header도 오버라이드
python3 "$SKILL_DIR/scripts/build_hwpx.py" --header my_header.xml --section my_section0.xml --output result.hwpx

# 메타데이터 설정
python3 "$SKILL_DIR/scripts/build_hwpx.py" --template report --section my.xml \
  --title "제목" --creator "작성자" --output result.hwpx
```

---

## 샘플 양식 구조 레퍼런스

### 샘플1: 보고서 기본 양식 (report)

**페이지 설정**: A4 가로(WIDELY), 좌우여백 5669, 상하여백 4251, 본문폭 48188

**표지 구조**:
- 3행 1열 표 (borderFillIDRef="4"): 상단바 + 문서제목 + 하단바
- 부서/담당/연락처 3열 표 (borderFillIDRef="5")
- 결재 테이블 (3×3 셀, 서명란 포함)

**본문 구조** (2페이지~):
- 섹션 헤더: 3열 표 (Ⅰ/Ⅱ/... 번호 배지 + 제목)
  - borderFillIDRef="32" (번호 셀, 진한 배경)
  - borderFillIDRef="6" (구분선 셀)
  - borderFillIDRef="7" (제목 셀)
- 본문 폰트 계층:
  - □ 항목: charPrIDRef="23" (헤드라인M 15pt)
  - ○ 항목: charPrIDRef="16" (휴먼명조 14pt)
  - - 항목: charPrIDRef="16" (휴먼명조 14pt)
  - ※ 주석: charPrIDRef="25" (휴먼명조 11pt)

**주요 charPr ID (report)**:

| ID | 설명 |
|----|------|
| 2 | 기본 본문 (맑은고딕 계열) |
| 7 | 섹션 제목 (볼드) |
| 14 | 본문 내용 |
| 16 | 휴먼명조 14pt |
| 18 | 섹션 번호 (Ⅰ,Ⅱ,...) |
| 23 | 헤드라인M 15pt (□ 항목) |
| 25 | 휴먼명조 11pt (※ 주석) |
| 26 | 맑은고딕 12pt 볼드 (표 헤더) |
| 27 | 맑은고딕 12pt (표 내용) |

### 샘플2: 보고서 요약 양식 (report_summary, 1페이지)

**페이지 설정**: A4 가로(WIDELY), 좌우여백 5669, 상단여백 4251, 하단여백 4252, 본문폭 48188

**표지 구조**: 3행 1열 표
- 행1: 상단 컬러바 (borderFillIDRef="5", 얇은 줄)
- 행2: 문서제목 (charPrIDRef="16", HY헤드라인M 18pt, CENTER)
- 행3: 하단 컬러바 (borderFillIDRef="7", 얇은 줄)

**본문 구조** (단일 페이지):
- 소속/날짜 라인: charPrIDRef="8"
- 섹션 헤더: styleIDRef="1" + charPrIDRef="7" (볼드)
- 본문 내용: styleIDRef="2" + charPrIDRef="14" (들여쓰기 1000)
- 세부 항목: styleIDRef="3" + charPrIDRef="17" (들여쓰기 2000)
- 붙임 헤더: 3열 표 (borderFillIDRef="10")
  - 셀1: "붙임" 라벨 (charPrIDRef="18")
  - 셀2: 구분선
  - 셀3: 붙임 제목 (charPrIDRef="7")

**주요 charPr ID (report_summary)**:

| ID | 설명 |
|----|------|
| 7 | 섹션 헤더 볼드 |
| 8 | 소속/날짜 라인 |
| 11 | 극소 빈줄용 |
| 12 | 붙임 영역 기본 |
| 13 | 극소 빈줄용 |
| 14 | 본문 내용 |
| 16 | HY헤드라인M 18pt (문서제목) |
| 17 | 세부 항목 |
| 18 | 붙임 라벨 |
| 19 | 구분선 셀용 |

**주요 paraPr ID (report_summary)**:

| ID | styleIDRef | 설명 |
|----|-----------|------|
| 20 | 0 | 소속/날짜, 기본 정렬 |
| 21 | 0 | 표지 제목 CENTER |
| 22 | 0 | secPr 포함 첫 문단 |
| 23 | 0 | 극소 빈줄 |
| 25 | 1 | 섹션 헤더 (좌측 강조선) |
| 26 | 2 | 본문 내용 (left 1000) |
| 27 | 3 | 세부 항목 (left 2000) |
| 28 | 1 | 섹션 간 여백 |
| 29 | 1 | 붙임 헤더 |
| 30 | 0 | 구분선 셀 |

---

## section0.xml 작성 가이드

### 필수 구조 (모든 양식 공통)

section0.xml의 첫 문단(`<hp:p>`)의 첫 런(`<hp:run>`)에 반드시 `<hp:secPr>`과 `<hp:colPr>` 포함:

```xml
<hp:p id="고유ID" paraPrIDRef="0" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="0">
    <hp:secPr id="" textDirection="HORIZONTAL" spaceColumns="1134" tabStop="8000"
              outlineShapeIDRef="1" memoShapeIDRef="0" textVerticalWidthHead="0" masterPageCnt="0">
      <hp:grid lineGrid="0" charGrid="0" wonggojiFormat="0"/>
      <hp:startNum pageStartsOn="BOTH" page="0" pic="0" tbl="0" equation="0"/>
      <hp:visibility hideFirstHeader="0" hideFirstFooter="0" hideFirstMasterPage="0"
                     border="SHOW_ALL" fill="SHOW_ALL" hideFirstPageNum="0"
                     hideFirstEmptyLine="0" showLineNumber="0"/>
      <hp:pagePr landscape="WIDELY" width="59528" height="84186" gutterType="LEFT_ONLY">
        <hp:margin header="2834" footer="2834" gutter="0" left="5669" right="5669"
                   top="4251" bottom="4252"/>
      </hp:pagePr>
    </hp:secPr>
    <hp:ctrl>
      <hp:colPr id="" type="NEWSPAPER" layout="LEFT" colCount="1" sameSz="1" sameGap="0"/>
    </hp:ctrl>
  </hp:run>
  <hp:run charPrIDRef="0"><hp:t/></hp:run>
</hp:p>
```

### 문단 패턴

```xml
<!-- 일반 문단 -->
<hp:p id="고유ID" paraPrIDRef="스타일ID" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="글자스타일ID">
    <hp:t>텍스트 내용</hp:t>
  </hp:run>
</hp:p>

<!-- 빈 줄 -->
<hp:p id="고유ID" paraPrIDRef="0" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="0"><hp:t/></hp:run>
</hp:p>

<!-- 서식 혼합 런 -->
<hp:p id="고유ID" paraPrIDRef="0" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="0"><hp:t>일반 텍스트 </hp:t></hp:run>
  <hp:run charPrIDRef="7"><hp:t>볼드 텍스트</hp:t></hp:run>
  <hp:run charPrIDRef="0"><hp:t> 다시 일반</hp:t></hp:run>
</hp:p>
```

### 표 작성법 (기본 패턴)

```xml
<hp:p id="고유ID" paraPrIDRef="0" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="0">
    <hp:tbl id="고유ID" zOrder="0" numberingType="TABLE" textWrap="TOP_AND_BOTTOM"
            textFlow="BOTH_SIDES" lock="0" dropcapstyle="None" pageBreak="CELL"
            repeatHeader="1" rowCnt="행수" colCnt="열수" cellSpacing="0"
            borderFillIDRef="5" noAdjust="0">
      <hp:sz width="47688" widthRelTo="ABSOLUTE" height="전체높이" heightRelTo="ABSOLUTE" protect="0"/>
      <hp:pos treatAsChar="1" affectLSpacing="0" flowWithText="1" allowOverlap="0"
              holdAnchorAndSO="0" vertRelTo="PARA" horzRelTo="PARA" vertAlign="TOP"
              horzAlign="LEFT" vertOffset="0" horzOffset="0"/>
      <hp:outMargin left="283" right="283" top="283" bottom="283"/>
      <hp:inMargin left="141" right="141" top="141" bottom="141"/>
      <hp:tr>
        <hp:tc name="" header="0" hasMargin="0" protect="0" editable="0" dirty="0" borderFillIDRef="셀테두리ID">
          <hp:subList id="" textDirection="HORIZONTAL" lineWrap="BREAK" vertAlign="CENTER"
                     linkListIDRef="0" linkListNextIDRef="0" textWidth="0" textHeight="0"
                     hasTextRef="0" hasNumRef="0">
            <hp:p id="고유ID" paraPrIDRef="스타일ID" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
              <hp:run charPrIDRef="글자스타일ID"><hp:t>셀 내용</hp:t></hp:run>
            </hp:p>
          </hp:subList>
          <hp:cellAddr colAddr="0" rowAddr="0"/>
          <hp:cellSpan colSpan="1" rowSpan="1"/>
          <hp:cellSz width="열너비" height="행높이"/>
          <hp:cellMargin left="141" right="141" top="141" bottom="141"/>
        </hp:tc>
      </hp:tr>
    </hp:tbl>
    <hp:t/>
  </hp:run>
</hp:p>
```

### report_summary 1페이지 보고서 섹션 패턴

```xml
<!-- 섹션 헤더 -->
<hp:p id="고유ID" paraPrIDRef="25" styleIDRef="1" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="7"><hp:t>섹션 제목</hp:t></hp:run>
</hp:p>

<!-- 본문 내용 (들여쓰기 1000) -->
<hp:p id="고유ID" paraPrIDRef="26" styleIDRef="2" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="14"><hp:t>본문 내용</hp:t></hp:run>
</hp:p>

<!-- 세부 항목 (들여쓰기 2000) -->
<hp:p id="고유ID" paraPrIDRef="27" styleIDRef="3" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="17"><hp:t>- 세부 항목</hp:t></hp:run>
</hp:p>

<!-- 섹션 간 빈줄 -->
<hp:p id="고유ID" paraPrIDRef="0" styleIDRef="0" pageBreak="0" columnBreak="0" merged="0">
  <hp:run charPrIDRef="15"><hp:t/></hp:run>
</hp:p>
```

---

## 워크플로우 2: 기존 문서 편집 (unpack → Edit → pack)

```bash
source "$VENV"

# 1. HWPX → 디렉토리 (XML pretty-print)
python3 "$SKILL_DIR/scripts/office/unpack.py" document.hwpx ./unpacked/

# 2. XML 직접 편집
#    본문: ./unpacked/Contents/section0.xml
#    스타일: ./unpacked/Contents/header.xml

# 3. 다시 HWPX로 패키징
python3 "$SKILL_DIR/scripts/office/pack.py" ./unpacked/ edited.hwpx

# 4. 검증
python3 "$SKILL_DIR/scripts/validate.py" edited.hwpx
```

---

## 워크플로우 3: 읽기/텍스트 추출

```bash
source "$VENV"

# 순수 텍스트
python3 "$SKILL_DIR/scripts/text_extract.py" document.hwpx

# 테이블 포함
python3 "$SKILL_DIR/scripts/text_extract.py" document.hwpx --include-tables

# 마크다운 형식
python3 "$SKILL_DIR/scripts/text_extract.py" document.hwpx --format markdown
```

### Python API

```python
from hwpx import TextExtractor
with TextExtractor("document.hwpx") as ext:
    text = ext.extract_text(include_nested=True, object_behavior="nested")
    print(text)
```

---

## 워크플로우 4: 검증

```bash
source "$VENV"
python3 "$SKILL_DIR/scripts/validate.py" document.hwpx
```

검증 항목: ZIP 유효성, 필수 파일 존재, mimetype 내용/위치/압축방식, XML well-formedness

---

## 워크플로우 5: 레퍼런스 기반 자동채우기 (첨부 양식 + 주제 입력)

### 흐름

1. **분석** — `analyze_template.py`로 레퍼런스 문서 심층 분석
2. **header.xml 추출** — 레퍼런스의 스타일 정의를 그대로 사용
3. **슬롯 매핑** — 채워야 할 텍스트 위치(`<hp:t>`) 목록 작성
4. **내용 생성** — 주제에 맞는 내용으로 각 슬롯 채우기
5. **빌드** — 추출한 header.xml + 새 section0.xml로 빌드
6. **검증** — `validate.py` + `page_guard.py` (실패 시 재수정)

```bash
source "$VENV"

# 1. 심층 분석
python3 "$SKILL_DIR/scripts/analyze_template.py" reference.hwpx

# 2. header.xml과 section0.xml 추출
python3 "$SKILL_DIR/scripts/analyze_template.py" reference.hwpx \
  --extract-header /tmp/ref_header.xml \
  --extract-section /tmp/ref_section.xml

# 3. 새 section0.xml 작성 (슬롯 채우기)
# 4. 빌드
python3 "$SKILL_DIR/scripts/build_hwpx.py" \
  --header /tmp/ref_header.xml \
  --section /tmp/new_section0.xml \
  --output result.hwpx

# 5. 검증
python3 "$SKILL_DIR/scripts/validate.py" result.hwpx

# 6. 쪽수 가드
python3 "$SKILL_DIR/scripts/page_guard.py" \
  --reference reference.hwpx \
  --output result.hwpx
```

---

## 스크립트 요약

| 스크립트 | 용도 |
|----------|------|
| `scripts/build_hwpx.py` | 핵심 — 템플릿 + XML → HWPX 조립 |
| `scripts/analyze_template.py` | HWPX 심층 분석 (레퍼런스 기반 생성의 청사진) |
| `scripts/office/unpack.py` | HWPX → 디렉토리 (XML pretty-print) |
| `scripts/office/pack.py` | 디렉토리 → HWPX (mimetype first) |
| `scripts/validate.py` | HWPX 파일 구조 검증 |
| `scripts/page_guard.py` | 레퍼런스 대비 페이지 드리프트 위험 검사 (필수 게이트) |
| `scripts/text_extract.py` | HWPX 텍스트 추출 |

---

## 단위 변환

| 값 | HWPUNIT | 의미 |
|----|---------|------|
| 1pt | 100 | 기본 단위 |
| 10pt | 1000 | 기본 글자크기 |
| 1mm | 283.5 | 밀리미터 |
| 1cm | 2835 | 센티미터 |
| A4 폭 | 59528 | 210mm |
| A4 높이 | 84186~84188 | 297mm |
| 좌우여백 | 5669 | 약 20mm |
| 본문폭 | 47688~48188 | 약 168~170mm |

---

## Critical Rules

1. **HWPX만 지원**: `.hwp`(바이너리) 파일은 지원하지 않는다. 사용자가 `.hwp` 파일을 제공하면 한글 오피스에서 `.hwpx`로 다시 저장하도록 안내할 것. (파일 → 다른 이름으로 저장 → 파일 형식: HWPX)
2. **secPr 필수**: section0.xml 첫 문단의 첫 run에 반드시 secPr + colPr 포함
3. **mimetype 순서**: HWPX 패키징 시 mimetype은 첫 번째 ZIP 엔트리, ZIP_STORED
4. **네임스페이스 보존**: XML 편집 시 `hp:`, `hs:`, `hh:`, `hc:` 접두사 유지
5. **itemCnt 정합성**: header.xml의 charProperties/paraProperties/borderFills itemCnt가 실제 자식 수와 일치
6. **ID 참조 정합성**: section0.xml의 charPrIDRef/paraPrIDRef가 header.xml 정의와 일치
7. **venv 사용**: 프로젝트의 `.venv/bin/python3` (lxml 패키지 필요)
8. **검증**: 생성 후 반드시 `validate.py`로 무결성 확인
9. **레퍼런스**: 상세 XML 구조는 `$SKILL_DIR/references/hwpx-format.md` 참조
10. **build_hwpx.py 우선**: 새 문서 생성은 build_hwpx.py 사용 (python-hwpx API 직접 호출 지양)
11. **빈 줄**: `<hp:t/>` 사용 (self-closing tag)
12. **레퍼런스 우선 강제**: 사용자가 HWPX를 첨부하면 반드시 `analyze_template.py` + 추출 XML 기반으로 복원/재작성할 것
13. **examples 폴더 미사용**: 작업 중 `.claude/skills/hwpx/examples/*` 파일은 읽기/참조/복사에 사용하지 말 것
14. **쪽수 동일 필수**: 레퍼런스 기반 작업에서는 최종 결과의 쪽수를 레퍼런스와 동일하게 유지할 것
15. **무단 페이지 증가 금지**: 사용자 명시 요청/승인 없이 쪽수 증가를 유발하는 구조 변경 금지
16. **구조 변경 제한**: 사용자 요청이 없는 한 문단/표의 추가·삭제·분할·병합 금지 (치환 중심 편집)
17. **page_guard 필수 통과**: `validate.py`와 별개로 `page_guard.py`를 반드시 통과해야 완료 처리
18. **자동채우기 레이아웃 보존**: autofill 모드에서도 표 구조/셀 크기/스타일 ID 변경 금지, 텍스트가 길면 요약
19. **1페이지 보고서 요약 양식**: report_summary 양식은 반드시 1페이지로 유지. 내용이 많으면 핵심만 요약하여 페이지 초과 방지
