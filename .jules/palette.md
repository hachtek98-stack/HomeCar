## 2024-05-24 - explicit-text-input-labels
**Learning:** Relying solely on `placeholder` attributes for React Native TextInputs is insufficient for screen reader accessibility, as context is lost when typing begins.
**Action:** Always pair inputs with explicit `<Text>` labels linked via `nativeID` and `accessibilityLabelledBy` (or `accessibilityLabel`) to ensure continuous context and screen reader accessibility.

## 2026-06-07 - explicit-touchable-semantics
**Learning:** Custom interactive elements like `TouchableOpacity` in React Native lack default accessibility semantics and are not consistently announced as interactive buttons by screen readers.
**Action:** Always explicitly provide an `accessibilityRole="button"` and appropriate `accessibilityLabel`/`accessibilityHint` on custom `TouchableOpacity` components to ensure screen readers identify them correctly.
