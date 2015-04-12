# Tutorial - Getting Started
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

    PojoValidator pojoValidator = new PojoValidator();
    // Lets make sure that we have a getter and a setter for every field defined.
    pojoValidator.addRule(new SetterMustExistRule());
    pojoValidator.addRule(new GetterMustExistRule());

    // Lets also validate that they are behaving as expected (i.e. no value tampering occurs).
    pojoValidator.addTester(new SetterTester());
    pojoValidator.addTester(new GetterTester());
    
    // Start the Test
    pojoValidator.runValidation(personPojo);
  }
}
```
Now whenever you add a field in class _Person_ or remove a field, the this test will ensure that you've followed the two basic rules of adding a getter and setter, as well as their behavior is preserved.

