# Tutorial 2. Simple Bulk Validation, Single Package
## All my Pojos are in package _com.mycompany.data_.
Suppose that now instead of writing one test per class you'd like to validate that all your POJO's that are used for data transfer in and out of the database or some other system are behaving correctly.

``` Java
public class SinglePackageTest {
  // The package to be tested
  private String packageName = "com.mycompany.data";

  @Test
  public void validate() {
    Validator validator = ValidatorBuilder.create()
                            .with(new SetterMustExistRule(),
                                  new GetterMustExistRule())
                            .with(new SetterTester(),
                                  new GetterTester())
                            .build();
    validator.validate(packageName);
  }
}
```