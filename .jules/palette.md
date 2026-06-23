## 2024-05-24 - explicit-text-input-labels
**Learning:** Relying solely on `placeholder` attributes for React Native TextInputs is insufficient for screen reader accessibility, as context is lost when typing begins.
**Action:** Always pair inputs with explicit `<Text>` labels linked via `nativeID` and `accessibilityLabelledBy` (or `accessibilityLabel`) to ensure continuous context and screen reader accessibility.

## 2024-05-24 - explicit-touchable-accessibility
**Learning:** Custom interactive components like `TouchableOpacity` in React Native do not implicitly provide context to screen readers, leaving users without information on what the element does.
**Action:** Always add explicit accessibility props (`accessibilityRole="button"`, `accessibilityLabel`, and `accessibilityHint`) to interactive elements to ensure clear context and semantic meaning for assistive technologies.

## 2024-05-24 - explicit-touchable-accessibility-correction
**Learning:** In React Native, `TouchableOpacity` is accessible by default and reads the concatenated text of its children. Adding `accessibilityRole="button"` and `accessibilityHint` provides interaction context, but adding `accessibilityLabel` overrides and hides child text elements from screen readers.
**Action:** Avoid adding `accessibilityLabel` to a `TouchableOpacity` containing text children.
