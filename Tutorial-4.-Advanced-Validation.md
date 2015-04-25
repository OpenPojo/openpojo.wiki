# Tutorial 3. Advanced Validation
## The Problem
It is rarely the case that all you want to do is just validate getters and setters.<br>
##### Have you ever
* *Missed* a serialVersionUID on a serializable?
* Declared something as *int* then resorted to -1 to indicate its not set?
  * Or regretted using a *primitive boolean* because you needed three states later on (unset, true and false)?
* Declared a field *static* and modified it accidentally causing all sorts of issues?
* Accidentally *shadowed a field* declared in a parent class?

If any of this rings a bell, you aren't alone, I have done it too, and that is why you'll want your PojoValidator to **get smarter** about what it looks for, a LOT smarter.

## Possible Solution
To make our PojoValidator smarter, we'll load it up with rules, we want to be careful around what we load it up with and the compatibility of some of those rules, here is a good list to start with:

``` Java
public class PojoTest {
  // Configured for expectation, so we know when a class gets added or removed.
  private static final int EXPECTED_CLASS_COUNT = 1;

  // The package to test
  private static final String POJO_PACKAGE = "com.openpojo.samplepojo";

  private List<PojoClass> pojoClasses;
  private PojoValidator pojoValidator;

  @Before
  public void setup() {
    pojoClasses = PojoClassFactory.getPojoClasses(POJO_PACKAGE, null);

    pojoValidator = new PojoValidator();

    /****
     * Create Rules to validate structure of the classes
     ****/
    // Make sure we have a getter and setter
    pojoValidator.addRule(new GetterMustExistRule());
    pojoValidator.addRule(new SetterMustExistRule());

    // We don't want any primitives in our Pojos.
    pojoValidator.addRule(new NoPrimitivesRule());

    // Pojo's should stay simple, don't allow nested classes, anonymous or declared.
    pojoValidator.addRule(new NoNestedClassRule());

    // Static fields must be final
    pojoValidator.addRule(new NoStaticExceptFinalRule());

    // Serializable must have serialVersionUID
    pojoValidator.addRule(new SerializableMustHaveSerialVersionUIDRule());

    // Don't shadow parent's field names.
    pojoValidator.addRule(new NoFieldShadowingRule());

    // What about public fields, use one of the following rules
      // allow them only if they are static and final.
    pojoValidator.addRule(new NoPublicFieldsExceptStaticFinalRule());

      // Or you can be more restrictive and not allow ANY public fields in a Pojo.
    // pojoValidator.addRule(new NoPublicFieldsRule());

    // Finally, what if you are testing your Testing code?
    // Make sure your tests are properly named
    pojoValidator.addRule(new TestClassMustBeProperlyNamedRule());


    /****
     * Create Testers to validate the behavior of the classes at runtime.
     ****/
    // Make sure our setters and getters are behaving as expected.
    pojoValidator.addTester(new SetterTester());
    pojoValidator.addTester(new GetterTester());

    // We don't want any default values to any fields - unless they are declared final or are primitive.
    pojoValidator.addTester(new DefaultValuesNullTester());

  }

  @Test
  public void ensureExpectedPojoCount() {
    Assert.assertEquals("Classes added / removed?", EXPECTED_CLASS_COUNT, pojoClasses.size());
  }

  @Test
  public void testPojoStructureAndBehavior() {
   for (PojoClass pojoClass : pojoClasses)
     pojoValidator.runValidation(pojoClass);
   }
}
```