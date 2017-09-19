The purpose of the view, which is provided by the class `PasswordEditText` is to enter passwords. This class is extended from the class `EditText`, which has been discussed in the previous section. The changes of the child class in comparison to its parent class are not only restricted to the changed input type, which causes the entered characters to be replaced by dots, as the functionality to verify and visualize the password strength has also been added. The appearance of such a view can be seen in the example below:

![](https://github.com/michael-rapp/AndroidMaterialValidation/blob/master/doc/images/password_edittext.png)

In order to verify the password strength, multiple constraints can be added to an instance of the class `PasswordEditText`. Such constraints are meant to be implementations of the interface `Constraint` and therefore must implement the method `isSatisfied(Type):boolean`, which allows to determine, whether a specific value satisfies the constraint. When multiple constraints are added to a view, the fraction of satisfied constraints is calculated each time, the value of the `PasswordEditText` changes. The more constraints are satisfied, the stronger the entered password. The following methods can be used to add or remove constraints to or from an instance of the class `PasswordEditText`:

* `addConstraint(Constraint):void`
* `addAllConstraints(Collection<Constraint>):void`
* `addAllConstraints(Constraint[]):void`
* `removeConstraint(Constraint):void`
* `removeAllConstraints(Collection<Constraint>):void`
* `removeAllConstraints(Constraint[]):void`
* `removeAllConstraints():void`

In order to visualize the password strength, multiple helper texts can be added to the view. The order, which is used to add the helper text is relevant for the password strengths the individual texts represent. Helper texts, which have been added later, are considered to represent a higher password strength, than texts, which have been added earlier. Additionally, the color of the helper texts can be changed according to the password strength. The visualization of the password strength is updated whenever the view's text changes, by calculating the fraction of satisfied constraints and choosing the helper text and its color accordingly. The following methods can be used to add helper texts to a view or to remove them afterwards. The texts can not only be specified by passing instances of the type `CharSequence`, but also by passing the resource id of a string resource.

* `addHelperText(CharSequence):void`
* `addHelperTextId(int):void`
* `addAllHelperTexts(Collection<CharSequence>):void`
* `addAllHelperTextIds(Collection<Integer>):void`
* `addAllHelperTexts(CharSequence[]):void`
* `addAllHelperTextIds(int[]):void`
* `removeHelperText(CharSequence):void`
* `removeHelperTextId(int):void`
* `removeAllHelperTexts(Collection<CharSequence>):void`
* `removeAllHelperTextIds(Collection<Integer>):void`
* `removeAllHelperTexts(CharSequence[]):void`
* `removeAllHelperTextIds(int[]):void`
* `removeAllHelperTexts():void`

Adding the colors of the helper texts to an instance of the class `PasswordEditText` is possible by using the methods listed below. Methods, which allow to remove the colors afterwards, are also provided. The colors can either be specified by using integer representations like provided by the Android SDK class `Color`, or by passing the resource id of a color resource.

* `addHelperTextColor(int):void`
* `addHelperTextcolorId(int):void`
* `addAllHelperTextColors(Collection<Integer>):void`
* `addAllHelperTextColorIds(Collection<Integer>):void`
* `addAllHelperTextColors(int[]):void`
* `addAllHelperTextColorIds(int[]):void`
* `removeHelperTextColor(int):void`
* `removeHelperTextColorId(int):void`
* `removeAllHelperTextColors(Collection<Integer>):void`
* `removeAllHelperTextColorIds(Collection<Integer>):void`
* `removeAllHelperTextColors(int[]):void`
* `removeAllHelperTextColorIds(int[]):void`
* `removeAllHelperTextColors():void`

It is recommended to add an equal number of helper texts and helper text colors to the view. Also the number of helper texts should be greater by one than the number of constraints in order to achieve a precise visualization of the actual password strength. Nevertheless, the verification of the password strength will also work, if a deviant number is added. The library provides a few pre-defined constraints, which will discuseed in the last section of this documentation.