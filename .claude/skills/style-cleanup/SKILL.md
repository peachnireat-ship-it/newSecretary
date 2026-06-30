---
name: style-cleanup
description: newSecretary의 React Native StyleSheet 정리 스킬. 인라인 스타일을 StyleSheet.create로 이관하고 미사용 스타일을 제거한다. "인라인 스타일 제거", "스타일 정리", "StyleSheet 이관", "style-guard 실행" 같은 요청이 오면 반드시 이 스킬을 사용한다.
---

## 정리 원칙

스타일 정리의 목적은 **가독성과 성능** 향상이다. StyleSheet.create는 스타일을 네이티브 레이어에서 한 번만 계산하게 해준다. 인라인 스타일은 렌더링마다 새 객체를 생성하므로 성능에 불리하다.

## 동적 vs 정적 스타일 판단 기준

**인라인 유지 (동적):**
- `insets.top`, `insets.bottom` 등 SafeArea 값
- `Animated.Value` 기반 스타일
- 조건부 색상 (`isActive ? C.blue : C.gray`)
- 런타임에 계산되는 값 (`{ width: itemWidth }`)

**StyleSheet으로 이관 (정적):**
- 고정 숫자값 (`{ padding: 16, borderRadius: 8 }`)
- 고정 색상 (`{ backgroundColor: C.white }`)
- 고정 레이아웃 (`{ flex: 1, flexDirection: 'row' }`)

판단이 불명확하면 인라인 유지 후 오케스트레이터에 보고한다.

## 정리 절차

1. 대상 파일의 모든 인라인 스타일을 목록화한다
2. 동적/정적 분류 기준으로 분류한다
3. 정적 스타일을 `StyleSheet.create` 블록으로 이관한다
4. 기존 `StyleSheet.create`에 중복된 항목이 있으면 병합한다
5. 코드 내에서 참조되지 않는 StyleSheet 항목을 제거한다

## 완료 보고 형식

```
이관된 인라인 스타일: N개
추가한 StyleSheet 항목: [항목명 목록]
제거된 미사용 스타일: [항목명 목록]
인라인 유지 항목: [사유 포함]
```
