# Getting Started
## Setting up

You will need the following
  1. JDK 1.5+
  2. OpenPojo jar in your classpath - see http://bit.ly/openpojo-latest or [Maven](http://search.maven.org/#search%7Cga%7C1%7Cg%3Acom.openpojo)
  3. Optional - [ASM 5.03+](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.ow2.asm%22), will only be needed if you plan to test abstract classes - http://asm.ow2.org/.

## Simple Test
Suppose you have the following class _Person_ that you would like to test its getters and setters.

``` Java
public class Person {
  private String name;

  public void setName(String name) {
    this.name = name;
  }    

  public String getName() {
    return name;
  }
}
```

To test it you'll need the following JUnit test
``` Java
public class PersonTest {
  @Test
  public void validateSettersAndGetters() {
    PojoClass personPojo = PojoClassFactory.getPojoClass(Person.class);
    Validator validator = ValidatorBuilder.create()
                            // Lets make sure that we have a getter and a setter for every field defined.
                            .with(new GetterMustExistRule())
                            .with(new SetterMustExistRule())
                            // Lets also validate that they are behaving as expected
                            .with(new SetterTester())
                            .with(new GetterTester())
                            .build();

    // Start the Test
    validator.validate(personPojo);
  }
}
```
Now whenever you add a field in class _Person_ or remove a field, the this test will ensure that you've followed the two basic rules of adding a getter and setter, as well as their behavior is preserved.

