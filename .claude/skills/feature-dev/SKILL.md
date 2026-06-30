---
name: feature-dev
description: newSecretary Expo/React Native 기능 구현 가이드. 화면 추가, AsyncStorage CRUD, AI API 호출, 네비게이션 연결 등 모든 코드 작성 시 이 스킬을 사용한다. "화면 만들어줘", "기능 추가해줘", "AsyncStorage 저장", "AI 연동" 같은 요청이 오면 반드시 이 스킬을 로드한다.
---

## 기술 스택

- **Expo SDK 54** — docs.expo.dev/versions/v54.0.0/ 참조
- **React Native 0.81.5** + React 19.1.0
- **AsyncStorage** — 로컬 저장소 (서버 없음)
- **React Navigation** — 네비게이션 (필요 시 설치)

## 구현 전 필수 확인

1. `CLAUDE.md`를 읽고 현재 앱 구조, 데이터 모델, 테마 색상을 파악한다
2. `src/theme.js`가 존재하면 색상 객체를 확인하고 하드코딩 대신 반드시 참조한다
3. `src/services/storage.js`가 존재하면 기존 AsyncStorage 키 컨벤션을 따른다

## AsyncStorage 규칙

- 키 컨벤션: `{엔티티}_v{버전}_{식별자}` (예: `schedules_v1_${userId}`)
- 버전 접미사(`_v1`)를 포함하여 향후 마이그레이션을 대비한다
- 저장/읽기/삭제를 하나의 서비스 함수로 캡슐화한다

## AI API 호출 규칙

- Groq/Grok API 호출 시 반드시 `raw: true` 옵션을 포함한다 (스트리밍 파싱 오류 방지)
- 시스템 프롬프트는 별도 빌더 함수로 분리하여 재사용한다
- API 키는 `src/services/storage.js`의 설정 로드 함수를 통해 가져온다

## 화면(Screen) 구현 패턴

```js
// 기본 화면 구조
import { View, StyleSheet } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';

export default function ExampleScreen() {
  const insets = useSafeAreaInsets();
  return (
    <View style={[styles.container, { paddingTop: insets.top }]}>
      {/* 콘텐츠 */}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff' },
});
```

- `useSafeAreaInsets()`의 `insets.top/bottom`은 동적 값이므로 인라인 스타일로 유지한다
- 정적 스타일은 `StyleSheet.create`에 넣는다

## 스타일 규칙 요약

- 색상: `src/theme.js`의 색상 객체 사용, 하드코딩 금지
- 동적 스타일(조건부 색상, Animated, insets): 인라인 유지
- 정적 스타일: `StyleSheet.create`로 이관

## 완료 보고 형식

```
수정 파일: [파일 경로 목록]
변경 내용: [기능별 1~2줄 요약]
스타일 가이드 준수: [준수 / 인라인 잔존 항목 있음 (사유)]
```
