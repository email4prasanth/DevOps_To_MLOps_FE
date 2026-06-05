## Feature engineering
- Feature engineering taking raw data perform selecting, transforming data features to help machine learning model to perform better.
- Cool Drink Sales Example in college campus
```sh
- Suppose you have this original data:
| Date       | Temperature | Store Location | Cool Drink Sales |
| ---------- | ----------- | -------------- | ---------------- |
| 05-06-2026 | 38°C        | Chennai        | 500              |

- After Feature Engineering
| Date       | Temperature | Store Location | Day    | Month | Season | Holiday   | HotDay | ExamPeriod | EventDay  |
| ---------- | ----------- | -------------- | ------ | ----- | ------ | --------- | ------ | ------     | ------    |
| 05-06-2026 | 38°C        | Chennai        | Friday | June  | Summer | No        | Yes    | Yes        | Yes       |
- ExamPeriod: Indicates whether internal exams, semester exams, or lab examinations are being conducted. This may vary across different years and departments.
- EventDay: Indicates whether any college-wide event (e.g., cultural fest, sports day, symposium, placement drive) is taking place and applies to the entire campus.
```
- Instead of giving only Date = 05-06-2026, we give more meaningful information like Friday (), Summer, Hot Day, which helps the model better predict cool drink sales.

### Types of features

- Feature Preprocessing = Improve existing features.
- Feature Generation = Create new features from existing data.
