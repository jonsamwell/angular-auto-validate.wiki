If you wish to only have auto-validate working on specific forms you would be best to globally disable the library and enable it on specific forms.

Firstly disabled the library global.

```
   function RunFn(validator) {
      validator.defaultFormValidationOptions.disabled= true;
    }
    
    RunFn.$inject = [
      'validator'
    ];
    
    app.run(RunFn);
```

Then enable it on a per form basis:

```
<form ng-sumbit="vm.submit()" disable-dynamic-validation="false" novalidate>
   ....
</form>
```

