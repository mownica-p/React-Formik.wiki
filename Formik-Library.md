Formik provides a robust set of components and methods to manage forms in React applications effectively. Here’s a comprehensive list of the core components and methods available in Formik:

### Formik Core Components

1. **`Formik`**
   - The main component that wraps your form. It provides the context for form state and handlers.

2. **`Form`**
   - A wrapper component that automatically handles form submission and helps manage form states. It's a replacement for the standard HTML `<form>` element.

3. **`Field`**
   - A component that connects an input to Formik's state, handling value and change events automatically. It can be used for various input types.

4. **`ErrorMessage`**
   - A component used to display an error message for a specific field, making it easy to manage validation feedback.

5. **`FastField`**
   - Similar to `Field`, but optimized for performance. It only re-renders when its own state changes, not when the entire form's state changes.

6. **`useFormik`**
   - A React hook to manage form state and behavior without using the Formik component. Ideal for custom form setups.

7. **`useField`**
   - A hook that connects an input to Formik state, providing field-level state and handlers.

8. **`useFormikContext`**
   - A hook that provides access to the Formik context, allowing you to access form state and helper methods from anywhere in your component tree.

### Formik Methods

When you utilize `useFormik()` or access methods via the Formik context in the `Formik` component, you get access to the following methods:

1. **`handleSubmit`**
   - A method to handle form submission, validating the form and calling the `onSubmit` method.

2. **`handleChange`**
   - A method that is called when the user changes the value of an input. It updates the Formik state.

3. **`handleBlur`**
   - A method that is called when an input loses focus. It marks the field as "touched" and can trigger validation.

4. **`resetForm(nextState)`**
   - Resets the form to its initial state or to the specified next state.

5. **`setErrors(errors)`**
   - Sets error messages for the form or specific fields.

6. **`setFieldError(field, value)`**
   - Sets an error message for a specific field.

7. **`setFieldValue(field, value)`**
   - Programmatically sets the value for a specific field.

8. **`setFieldTouched(field, value)`**
   - Marks a field as touched, which can trigger any associated validation.

9. **`setFormikState(stateOrCb)`**
   - Allows for updating the entire form state or a part of it using a callback.

10. **`setStatus(status)`**
    - Sets a status value for the form, typically used for managing submission state feedback.

11. **`setSubmitting(isSubmitting)`**
    - Sets the form’s submission state, useful for enabling or disabling the submit button.

12. **`setTouched(touched)`**
    - Sets the touched state of multiple fields to true or false.

13. **`setValues(values)`**
    - Sets the values of multiple fields in the form.

14. **`validateField(field)`**
    - Validates a specific field and returns any validation errors.

15. **`validateForm()`**
    - Validates the entire form and returns any errors.

16. **`getFieldProps(nameOrOptions)`**
    - A helper function that returns props needed for an input field, including value, onChange, and onBlur handlers.

17. **`getFieldMeta(name)`**
    - Returns metadata about a field, such as error messages and whether it has been touched or is valid.

18. **`registerField(name, meta)`**
    - Registers a field with Formik's internal state management.

19. **`unregisterField(name)`**
    - Unregisters a field from Formik's internal state management.

### Validation

Formik also integrates validation libraries and methods:

- **`validate`**: A function used to perform synchronous or asynchronous validation.
- **`validationSchema`**: A property that allows you to define a Yup validation schema directly within the Formik component.

### Summary

Formik provides a comprehensive set of components and utility methods, making form handling in React applications straightforward and efficient. Utilizing these tools allows developers to manage form state, validation, and submission processes seamlessly. For the latest features and updates, it's always a good idea to refer to the official [Formik documentation](https://formik.org/docs/overview).

