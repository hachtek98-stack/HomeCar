## 2024-05-24 - explicit-text-input-labels
**Learning:** Relying solely on `placeholder` attributes for React Native TextInputs is insufficient for screen reader accessibility, as context is lost when typing begins.
**Action:** Always pair inputs with explicit `<Text>` labels linked via `nativeID` and `accessibilityLabelledBy` (or `accessibilityLabel`) to ensure continuous context and screen reader accessibility.

## 2024-05-24 - accessible-touchables
**Learning:** Custom components using `TouchableOpacity` (like nested list items or header buttons) often lack semantic meaning for screen readers by default.
**Action:** Explicitly set `accessibilityRole="button"`, construct descriptive `accessibilityLabel`s (especially for complex list items containing multiple text nodes), and provide clear `accessibilityHint`s to ensure full screen reader compatibility in React Native.
