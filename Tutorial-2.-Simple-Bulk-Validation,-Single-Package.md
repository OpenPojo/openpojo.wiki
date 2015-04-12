# Tutorial 2. Simple Bulk Validation, Single Package
## All my Pojos are in package _com.mycompany.data_.
Suppose that now instead of writing one test per class you'd like to validate that all your POJO's that are used for data transfer in and out of the database or some other system are behaving correctly.

``` Java
public class SinglePackageTest {
  // The package to be tested
  private String packageName = "com.mycompany.data";

  private List<PojoClass> pojoClasses;
  private PojoValidator pojoValidator;

  @Before
  public void setup() {
    // Get all classes in the package
    pojoClasses = PojoClassFactory.getPojoClasses(packageName);

    // Setup the validation criteria
    pojoValidator = new PojoValidator();

    pojoValidator.addRule(new SetterMustExistRule());
    pojoValidator.addRule(new GetterMustExistRule());

    pojoValidator.addTester(new SetterTester());
    pojoValidator.addTester(new GetterTester());
  }

  @Test
  public void validate() {
    for (PojoClass pojoClass : pojoClasses)
      pojoValidator.runValidation(pojoClass);
  }
}
```