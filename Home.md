# Export Submission

## Description

Exporting a submission is being done on the End-User machine. It just gother the required information for the submission, and create the exported form.

A user can export either a form or an assessment submission, contains any of the following if he has the previllages to view them in the submission view page:
* For Forms:
> * Content
> * Metadata
> * History
> * Comments
* For Assessments:
> * Content
> * Questions
> * Result
> * Metadata
> * Comments

A submission for a form with **`multi-languages`** is being exported with the same direction and language displayed in the export view page. So, the selected culture does not matter. In other words, if the culture is selected to `English`, and the selected language to view the content of the form is `Arabic` and its direction is right to left, the exported submission will be in english, but with form content in arabic and direction as right to left.

## Libraries and overview of the solution
The used library to do the export is called `html2pdf`, a JavaScript library. It converts a pre-specified container into a canvas first generating an image, then puts this canvas in a pdf file.
So, to do the submission exportation, a hidden from the user container is first added, then when clicking on `Save`, the content of the submission is being filled in the conainer, and finally it is ready to be exported.

## Process Flow:
After chosing the content of the exported submission and clicking on `Save`, the following will happen:
1. Get the main information about the form/assessment:
> * Form Name.
> * Form Expiry Date.
> * Submission Date.
> * Form Status.
2. Get the json of the form.
> * For forms, if the form is translated, there will be a tjson for it, containing all the translations for the form fields. So, json for these forms is mapped in the tjson. Otherwise, for non translated forms, and translated or non translated assessments, the json of the form is used.
For translated forms, the tjosn of the form can be found in the submission view page in a hidden textarea with the id `#tjson`, but for non translated forms, the json can be found in also a hidden textarea with the id `#json-form-view`. For submission the content json is located in a hidden textarea with the id `#json-form-view`, and the questions json can be found in the hidden textarea with the id `#json-form-view-question`.
3. Create the new structure to contain the form/assessment fields and values and fill it with fields' names.
> * This is done with the function `getFormFields`.
4. Get the json of the values.
> * Submissions for both, forms and assessments, are stored in the page in a hidden textarea with the id `#values`. For assessments, this json has the values for both the content and the questions.
5. Fill the structure returned in step 3 with the values.
> * This is done with the function `fillFormValues`.
6. Decide what to view in the exported file.
> * This is done with two functions:
> > 1. `filterConditionals`.
> > 2. `filterSections`.
7. Render the form (labels and values) in the prepared container that will be converted to a `pdf` file.
8. Only for assessments submissions, steps `3, 5, 6, 7` are done twice, once for the content of the assessment, and once for the questions.
9. Clone -with some modifications- the rest parts of the submission (`Metadata, History, Comments`) from the actual submission to the container that will be exported. For the `Result Card` section, as it was being exported with Arabic texts being messed up in it, it was rebuilt using the data displayed in the view submission view page.
10. Export and save the submission.

## Implementation
All shared functions used to export a form or an assessment submission are located in `~\wwwroot\js\Helpers\export-submission.js`. Those functions are:
1. getFormFields.
 creates a new structure to hold all neccessery info to build the form
 the structure is the an object contains objects having the following structure:
```
 {
     label: the label of the input,
     type: the type of the input,
     values: array of values, usually holds one value, but for checkbox, it may hold multible,
     required: tells if the field is required,
     showIf: { an object tells if the field appears based on other field's value
         value: boolean value(true/ false),
         refName: conditional field name if existed or null,
         refValue: conditional field value if existed or null,
     },
     showIfOR: {
         value: boolean value(true / false),
         refName: conditional "or" field name if existed or null,
         refValues: conditional "or" field value if existed or empty array,
     },
     refSection: the first section this field is under or null,
     render: boolean value, tells if the field should be rendered or no,
     custom: { contains data based on the control
         long: longitude, if the control is location,
         lat: latitude, if the control is location,
         refId: id of the submission for the lookup field,
         subtype: header field subtype value,
         skipped: boolean value tells if the section is skiped or no
     }
 }
```

Every object from the previous structure is mapped using the name of the input. If the input has not name, it would be named `not_named-{i}` where {i} is an index indicate the current number of non-named inputs.

This function only loop over all fields, check if the field is exportable, get the labels and any other needed info, and add them all.

2. fillFormValues.
This function, doesn't return anything, but fills the values of the objects returned by `getFormFields`
> * Inputs: 
> > * formFields: object returned by `getFormFields`
> > * valuesJson: the json object that holds the values of the submission

This function just loop over the values submitted for the form/submission, check if the `formFields` has the name of the current value object, and the current value object has values, then the following is done:
> * If the field is location, it may be a longitude, latitude, title or description. So for now, only long and lat are added.
> * If the field is select, the form field already has all options, but all are initialized to `selected = false`. So, just loop through these options, search for the matching one, and set it as selected.
> * If the field is checkbox or radio group or autocomplete, the form field already has all options, but all are initialized to `selected = false`. So, just loop through these options, search for the matching one, and set it as selected.
> * If the field is lookup, create an array to contain the references IDs to the lookup values, then add the text value to the values array, and the id of the reference submission to the `idRef` array.
> * If the field is pageseparator, and if it has value `skip`, then the section is skipped. Else, the section is submitted.
> * For all other types, take the first (and only) value. but for an assessment field, we take the second value (the color) as well to set as the background color, and for date time fields, remove the 'T'.

Only for page separator, if it has no value, then it is added after the submit (the form is edited and a new pageseperator is added after the submission), so, we don't render it.

3. filterConditionals.
Set render flag to false if the field is based on other field's value that is not selected.
* Inputs:
> * form: objects returned by `getFormFields` with values filled by `fillFormValues`

This function loops through all inputs in the built structure in `getFormFields` and `fillFormValues`, see if the current input is shown if other input's value is selected. If not, this object is set to `render = false`.

4. filterSections.
This function sets render flag to false for all fields in a section if the section is based on other field's value that is not selected.
* Inputs:
> * form: objects returned by `getFormFields` with values filled by `fillFormValues`

This function loops through all inputs in the built structure in `getFormFields` and `fillFormValues`, see if the current input is in a section that has the attribute `render` set to true. If not, this object is set to `render = false`.

5. renderFormData.
As mentioned before, the used library to create the pdf file is `html2pdf`, takes an html element and render its content in the pdf. So, our job is to prepare the content of the pdf by creating the html element and filling it with the data.
* Inputs:
> * formData: objects returned by `getFormFields` with values filled by `fillFormValues`.
> * container: id of the html element that we will render the fields in.

This function loops through every input in `formData`, check if the `render` flag is set to true, then create the appropriate elements for its label and value, and finally add them to the container.

6. savePdf.
First, we define the setting for the exporting operation:
```
let opt = {
    margin: 0,
    filename: `${fileName}.pdf`,
    image: { type: 'jpeg', quality: 1 },
    html2canvas: { scale: 2, scrollX: 0, scrollY: 0, width: 793 },
    jsPDF: { unit: 'in', format: 'A4', orientation: 'portrait' }
};
```
Margin is the margin in the page. File name is the name of the file. Image, the type and quality of the exported image. html2canvas, has the width set to 793, which is the with of `A4` page.

Then, we just save the file.