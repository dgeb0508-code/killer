# 15장 이론 노트 v2 — 공동 집필 규칙 (모든 에이전트 공통)

## 목표
대면 이론 수업용 학생 자료. 전기 기계를 처음 보는 학부생이 혼자 읽어도 따라올 수 있게,
아주 기초(전하, 전류, 힘, 일)부터 한 계단씩 쌓아 15장(전동기의 원리, Hambley 교재 15.1–15.4절)까지 간다.
핵심 문장: "전류는 힘을, 움직임은 전압을 만든다."

## 가장 중요한 규칙: 결과만 던지지 않는다
- 모든 식은 둘 중 하나여야 한다.
  1. 앞에서 세운 것으로부터 **한 줄씩 유도**한다 (`derive` 상자 또는 본문 정렬식). 한 줄에서 다음 줄로 넘어갈 때 무엇을 했는지(대입, 양변에 곱함, 정의 사용 등) 말로 적는다.
  2. 더 이상 유도하지 않고 **받아들이는 물리 법칙**이면 `law` 상자에 넣고, 무엇을 말하는 법칙인지, 왜 그럴듯한지(직관/실험), 단위가 맞는지를 적는다. (예: 로렌츠 힘, 패러데이 법칙, 에너지 보존, 뉴턴 제2법칙, 옴의 법칙)
- "~이다", "~로 알려져 있다"로 끝나는 주장 금지. 이유를 대거나, 다른 부의 어디서 세웠는지 가리킨다(`\ref`).
- 사실 수치(예: 유도 전동기 출력 범위, 미국 전기 사용 비율)는 "교재에 따르면"으로 출처를 밝힌다. 유도할 수 없는 것은 그렇다고 말한다.
- 새 개념 하나마다: 정의 → 직관(그림 또는 일상 예) → 식 → 단위 확인 → 작은 숫자 예(`numcheck`) 순서.
- 다음 개념은 반드시 앞의 개념만으로 설명 가능해야 한다. 앞 부에서 가져오는 것은 `recall` 상자로 짧게 다시 적는다.
- 부호와 방향을 대충 넘기지 않는다(전류 방향, 힘 방향, 역기전력 극성, 전력의 부호).

## 문체
- 한국어, "~다" 체 (예: "힘은 오른쪽이다."). 짧은 문장. 전문 용어는 처음 나올 때 굵게 + 괄호 안에 영어(예: **역기전력**(back emf)).
- 기존 영상 대본의 용어를 따른다: 고정자, 회전자, 계자, 전기자, 역기전력, 정류자, 브러시, 무부하 속도, 발생 토크, 출력 토크, 자화 곡선, 레일 위 막대.
- 기호: 레일 막대는 소문자 i_A, e_A, 회전기는 대문자 I_A, E_A. 축의 각속도 \omega_m, 회전수 n_m. 단자 전압 V_T, 전기자 저항 R_A.
  B 자속 밀도[T], \phi 극당 자속[Wb], l 도체 길이, u 속도.

## LaTeX
- 공용 프리앰블 `preamble.tex`를 고치지 않는다. 필요한 매크로는 자기 파일 안에서 고유 이름(접두어 붙임)으로 정의한다.
- 각 부는 `parts/<ID>.tex` 하나. `\section{...}`으로 시작. `\newpage`, `\documentclass`, `\begin{document}` 넣지 않는다.
- 라벨은 접두어 필수: `\label{<ID>:...}` (예: `\label{F2:lorentz}`). 다른 부의 라벨 목록은 아래 "부 목록"의 라벨 약속을 쓴다.
- 쓸 수 있는 상자: `key`(핵심 문장), `formula[제목]`(정리된 식), `law[이름]`, `derive[제목]`, `numcheck`, `recall`, `more[제목]`, `think`(생각해 볼 질문), `problem{제목}`, `\given{주어진}{구할}`, 단계 머리 `\stp{..}`(뒤에 글) / `\stpd{..}`(바로 뒤에 수식 디스플레이), `\ans{..}`.
- 색 이름: colN(엔극 빨강), colS(에스극 파랑), colI(전류 노랑), colF(힘 빨강), colE(역기전력/자기장 보라), colV(전원 청록), colP(전력 초록), colK(핵심 주황). **cI, cV 같은 이름 금지(circuitikz와 충돌).**
- 단위는 siunitx `\SI{12}{V}`, `\si{N.m}`. `\SI{1/20}{..}` 같은 분수 금지.
- tcolorbox에 `halign=center` 쓰지 않는다(한글 자간이 벌어짐). 가운데 정렬은 `\centering`.
- 그림은 TikZ/circuitikz/pgfplots로 직접. 그림 속 글자가 선이나 다른 글자와 겹치지 않게 한다.
- 교재 식 번호(\tag)는 이것만 쓴다: (15.1) P_in=√3 V I cosθ, (15.2) P_out=T_out ω_m, (15.3) ω_m=2π n_m/60, (15.5) hp 환산, (15.6) η,
  (15.11) f=i l B, (15.12) e_A=Blu, (15.13) V_T=R_A i_A+e_A, (15.15) E_A=Kφω_m, (15.16) T_dev=Kφ I_A, (15.19) E_A ∝ n_m. 나머지 식은 번호 없이(`\[ \]`, `align*`) 쓰거나 `\label`만 단다.

## 검증 (각 에이전트 필수)
- 작업 디렉터리: /home/user/killer/ch15_live
- 컴파일 (자기 부만, 다른 에이전트와 겹치지 않게 jobname을 자기 ID로):
  xelatex -interaction=nonstopmode -output-directory=build -jobname=test_<ID> "\documentclass[11pt]{article}\input{preamble}\begin{document}\input{parts/<ID>}\end{document}"
  두 번 돌린다. `grep -nE "^!|Missing character|Overfull" build/test_<ID>.log` 가 비어야 한다(다른 부 라벨을 가리키는 undefined reference 경고는 괜찮다).
- 그림 확인: `pdftoppm -r 70 -png build/test_<ID>.pdf build/img_<ID>` 후 Read 도구로 쪽 이미지를 열어 겹침·잘림을 눈으로 본다.
- 모든 수치는 python3로 다시 계산한다.
- `build/` 밖의 다른 에이전트 파일을 건드리지 않는다. git 커밋하지 않는다.

## 부 목록 (순서, ID, 라벨 약속)
- F1 기초 ① 전기와 역학의 언어 — F1:charge, F1:kvl, F1:power, F1:energy, F1:work, F1:torque, F1:rpm, F1:cross
- F2 기초 ② 자기장, 힘, 유도 전압, 철 — F2:field, F2:flux, F2:lorentz, F2:wireforce, F2:motional, F2:faraday, F2:iron, F2:airgap, F2:saturation, F2:hysteresis, F2:eddy
- P1 전동기의 안과 밖 (영상 15-1) — P1:...
- P2 레일 위 막대 하나 (영상 15-2) — P2:...
- P3 회전 직류기 (영상 15-3) — P3:...
- P4 문제로 다지기: 레일 위 막대 (15-4) 와 회전 직류기 (15-5) — P4:...

## 자료
- 기존 v1 노트(결과만 던진 곳이 있는 이전 판): ch15_theory.tex (그림과 수치는 재사용 가능)
- 영상 대본 (원본 내용의 기준):
  /root/.claude/uploads/5e08282e-25f3-5b6c-9f91-e48025910388/9f1bdf33-15-1__________.md (15-1)
  /root/.claude/uploads/5e08282e-25f3-5b6c-9f91-e48025910388/84aa3504-15-2________.md (15-2)
  /root/.claude/uploads/5e08282e-25f3-5b6c-9f91-e48025910388/4473eaec-15-3_______.md (15-3)
  /root/.claude/uploads/5e08282e-25f3-5b6c-9f91-e48025910388/e125bfb7-15-4___________.md (15-4)
  /root/.claude/uploads/5e08282e-25f3-5b6c-9f91-e48025910388/a420eb3a-15-5____________.md (15-5)
