# Measure types

```dot
digraph "Measure Types" {
    rankdir=LR
    graph [id=database]
    node [shape=record]
    
    Measure [label="Measure|<1>measure_sid|<2>measure_type_id|<3>..."]
    MeasureType [label="Measure Type|<1>measure_type_id|<2>validity_start_date|<3>validity_end_date"]
    MeasureTypeDescription [label="Measure Type Description|<1>measure_type_id|<2>language_id|<3>description"]

    Measure:2 -> MeasureType:1
    MeasureTypeDescription:1 -> MeasureType:1
}
```