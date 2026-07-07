## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-07-07 - [Base64 Payload Optimization]
**Learning:** Returning large base64 image strings (`prescriptionImage`) in unfiltered list endpoints causes severe memory and bandwidth bottlenecks on the frontend.
**Action:** Always filter lists on the backend, especially when rows contain large string payloads like base64 images, rather than relying solely on client-side filtering.
