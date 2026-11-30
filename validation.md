# Validation

- Data format validation (required, type, length, etc.) belongs in Model `$validationRules`.
- Controllers must not define validation rules. Call the Model and read its errors.
- Business rule validation belongs in Services.
- Custom validation messages must use language keys.
- Provide Thai messages whenever custom messages are defined.
