The purpose of this library is to provide views, which can be validated according to the Material Design guidelines, as shown [here](http://www.google.com/design/spec/patterns/errors.html#errors-user-input-errors). The views, which are provided by the library are not extended from the corresponding views of the Android SDK, but are implemented as view groups, which contain the corresponding views as well as additional views, which are used to visualize validation errors. As the views are not extended from the API classes, which implement the corresponding views of the Android SDK, such instances can not be substituted. Instead the library's views provide the same methods as the original API classes and delegate them to the encapsulated view.

In order to be able to validate the values of the library's views, so called validators are used. Such validators must implement the interface `Validator`, which defines a `validate`-method, as well as getter methods, which allow to retrieve the message and icon, which should be shown when the validation fails. The library already provides multiple validators. When it is still necessary to implement a custom validator, the implementation should extended the abstract class `AbstractValidator`, as this class already provides an implementation of a validator's basic functionality.

All views, which are provided by the library, are extended from the class `AbstractValidateableView`, which provides the functionality, all of these views have in common, and therefore implements the interface `Validateable`. This interface defines the following methods, which can be used to add validators to a view:

* `addValidator(Validator):void`
* `addAllValidators(Collection<Validator>):void`
* `addAllValidators(Validator[]):void`

Additionally, the following methods, which can be used to remove a previously added validator from the view afterwards, are provided:

* `removeValidator(Validator):void`
* `removeAllValidators(Collection<Validator>):void`
* `removeAllValidators(Validator[]):void`
* `removeAllValidators():void`

A view's value can validated manually by calling the method `validate():boolean`. By default the validation is also automatically performed, when the view loses its focus or if its value has been changed. This behavior can be adjusted by using the following getter and setter methods:

| Getter and setter methods                                              | Description                                                                                          | Default value |
|------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------|
| `isValidatedOnValueChange():boolean` `validateOnValueChange(boolean):void` | Returns or sets, whether the view should be automatically validated, when its value has been changed | `true`          |
| `isValidatedOnFocusLost():boolean` `validateOnFocusLost(boolean):void`     | Returns or sets, whether the view should be automatically validated, when it has lost the focus      | `true`          |

Furthermore, the interface `Validateable` provides the possibility to add listeners, which therefore must implement the interface `ValidationListener`. This interface defines two methods, which will be called when a validation has succeeded, respectively has failed: On the one hand, the method `onValidationSuccess(Validateable):void`, which contains the validated view as its parameter, is called when a validation attempt has succeeded. On the other hand, the second method `onValidationFailure(Validateable,Validator):void` is called when a validation has failed. This listener method contains the validated view, as well as the validator, which has failed, as parameters.