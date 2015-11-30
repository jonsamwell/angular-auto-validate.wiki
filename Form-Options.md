todo

## Globally Change Default Form Options

See http://plnkr.co/edit/1aNcoJkWfpMpfJrcXS2T?p=preview

```
   function RunFn(validator) {
      validator.defaultFormValidationOptions.waitForAsyncValidators = true;
      validator.defaultFormValidationOptions.validateOnFormSubmit = true;
      validator.defaultFormValidationOptions.validateNonVisibleControls = true;
      validator.defaultFormValidationOptions.removeExternalValidationErrorsOnSubmit = true;
    }
    
    RunFn.$inject = [
      'validator'
    ];
    
    app.run(RunFn);
```