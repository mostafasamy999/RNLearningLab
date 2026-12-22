# React Native Onboarding Checklist (Mudabbir-Mobile-App)

**Stack:** Bare React Native `0.84.1` (Lab: `0.89.1`) · React `19.2.3` · TypeScript `5.8.3` · React Navigation 7 · Redux Toolkit · Axios · Socket.IO · i18next · Firebase/Notifee

---

## Phase 1: TypeScript & React Core (Days 1–2)
- [ ] Review TypeScript basics: `type`, `interface`, generics, `?.` optional chaining, `async/await` *(maps to Dart)*
- [ ] Understand Functional Components & `props` *(maps to `StatelessWidget`)*
- [ ] Practice `useState` *(maps to `StatefulWidget` + `setState`)*
- [ ] Practice `useEffect` with dependency array & cleanup *(maps to `initState` + `dispose`)*
- [ ] Practice `useRef`, `useMemo`, and `useCallback` (basics)

---

## Phase 2: React Native UI, Styling & Navigation (Days 3–4)
- [ ] Core components: `<View>`, `<Text>`, `<ScrollView>`, `<Image>`, `<TextInput>`
- [ ] Touchables & buttons: `<Pressable>`, `<TouchableOpacity>`
- [ ] Lists: `<FlatList>` with `keyExtractor` and `renderItem` *(maps to `ListView.builder`)*
- [ ] Styling: `StyleSheet.create({})` and Flexbox (`flexDirection`, `justifyContent`, `alignItems`)
- [ ] Safe area & responsive sizing: `react-native-safe-area-context` & `react-native-responsive-screen`
- [ ] `@react-navigation/native` + `native-stack`: navigating & passing params
- [ ] `@react-navigation/bottom-tabs` & `material-top-tabs`: tab navigation

---

## Phase 3: State Management, APIs & i18n (Days 5–7)
- [ ] `@reduxjs/toolkit`: `configureStore`, `createSlice`, reducers & actions *(maps to `Bloc`/`Cubit`)*
- [ ] `@reduxjs/toolkit`: `createAsyncThunk` for async API calls
- [ ] `react-redux`: reading state with `useSelector` & triggering actions with `useDispatch`
- [ ] `redux-persist` + `@react-native-async-storage/async-storage`: persisted state *(maps to `hydrated_bloc` + `shared_preferences`)*
- [ ] `axios`: base instance, headers, request/response interceptors *(maps to `dio`)*
- [ ] `socket.io-client`: connecting, `socket.on`, `socket.emit`, cleanup on unmount
- [ ] `i18next` + `react-i18next`: using `useTranslation()` and `t('key')` *(including RTL if used)*

---

## Phase 4: Explore & Trace Mudabbir-Mobile-App (Days 8–10)
- [ ] Run Debug build (`npm start` + `npm run android`) and open React Native DevTools (press `j` in Metro)
- [ ] Read `App.tsx` and trace: Redux `<Provider>` → Navigation → Screens
- [ ] Inspect the Redux store and list all slices in the project
- [ ] Inspect the Axios / API service setup (base URL, auth token, error handling)
- [ ] Trace 1 full screen end-to-end (UI → `dispatch` → Axios → Redux → UI update)
- [ ] Practice Fast Refresh: make a small UI edit, save (`⌘ + S`), verify live update, then revert (`git checkout -- .`)
- [ ] Build a Release APK successfully (`cd android && ./gradlew assembleRelease`)

---

## Phase 5: Project-Specific Native Libraries (Days 11–14 — As Needed)
- [ ] `@gorhom/bottom-sheet` (modal/scrollable bottom sheets)
- [ ] `react-native-reanimated` & `react-native-gesture-handler` (animations & gestures)
- [ ] `react-native-vision-camera` (in-app camera)
- [ ] `react-native-image-picker` & `@react-native-documents/picker` (picking photos & files)
- [ ] `@react-native-firebase/app` + `messaging` & `@notifee/react-native` (push & local notifications)
- [ ] `react-native-vector-icons` (icons)
- [ ] `react-native-pager-view` & `react-native-element-dropdown` (pagers & dropdowns)
- [ ] Complete your first real UI tweak or bug fix and open a Pull Request using `mostafa.samy.harmal@gmail.com`

---

## Daily Dev Shortcuts (Quick Reference)
- [ ] Start Metro: `npm start`
- [ ] Run Android Debug: `npm run android`
- [ ] Run Android Release: `npx react-native run-android --mode=release`
- [ ] Open JS Console / DevTools: press `j` in Metro terminal
- [ ] Reload app: press `r` in Metro terminal
- [ ] Native Android error logs: `adb logcat *:E`
