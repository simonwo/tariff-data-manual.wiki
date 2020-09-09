# Measure types

```diagram
classDiagram
    Measure --> MeasureType
    MeasureType --> MeasureTypeDescription
    
    Measure: measure_sid
    Measure: measure_type_id
    Measure: ...

    MeasureType: measure_type_id
    MeasureType: validity_start_date
    MeasureType: validity_end_date

    MeasureTypeDescription: measure_type_id
    MeasureTypeDescription: language_id
    MeasureTypeDescription: description
```