### Lombok.config
    lombok.addGeneratedAnnotation = false
    lombok.anyConstructor.suppressConstructorProperties = true
### Enabling Lombok handling in PaperParcel
    @ProcessorConfig(options = @PaperParcel.Options(isLombokEnabled = true))`
    package ...(Application class, interface)
### @RequiredArgsConstructor, @AllArgsConstructor
* `transient` field modifier has no effect on number of constructor parameters
### @Value
* no constructor present or annotated with `@Tolerate`
* `transient` fields must be initialized in declaration (will **not** go to constructor and parcel)
* `final` fields must **not** be initialized in declaration (will go to constructor and parcel)