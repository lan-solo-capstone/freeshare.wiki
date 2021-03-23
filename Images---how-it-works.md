### Image Upload

1. User will upload images using "attach file" on the item upload page.  ( Can be single or multiple files).
2. Selection of file will update the NewItemForm component local state.
3. handleSubmit button in NewItemForm component will feed the local state to thunk in item-jae redux store
4. In redux store, postNewItems thunk function will convert both form data & form files using FormData()method.  Both form data and files are supplied to axios call to trigger api/POST request.   Testing of the FormData () is tricky as you would only see empty object from console.log.  There is a code to visualize the converted form in thunk function.
5. In api,  