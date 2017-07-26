### Lombok.config
    lombok.addGeneratedAnnotation = false
    lombok.anyConstructor.suppressConstructorProperties = true
### Enabling Lombok handling in PaperParcel
    @ProcessorConfig(options = @PaperParcel.Options(isLombokEnabled = true))`
    package ...(Application class, interface)
If enabled `PaperParcel` processor will search for `@Data` and `@Value` annotations in the same classes that are annotated with `@PaperParcel`. If succeed it will wait for `Lombok` processor to generate accessor methods and constructors.
### @RequiredArgsConstructor, @AllArgsConstructor
* `transient` field modifier has no effect on number of constructor parameters
### @Value
* no constructor present or annotated with `@Tolerate`
* `transient` fields must be initialized in declaration (will **not** go to constructor and parcel)
* `final` fields must **not** be initialized in declaration (will go to constructor and parcel)
### AccessLevel.NONE usage
Should be avoided because in that case accessor methods are not generated and PaperParcel will fail.

Possible workarounds:
- make field `transient` (will not be used in generated parcel)
- remove annotation
- use access level different from `NONE`

Additional workaround if used with `@Setter`
- remove annotation, make field `final`, initialize it (or pass to a constructor)