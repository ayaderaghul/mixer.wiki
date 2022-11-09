# Rationale 
The `mixer` inputs `.html` and outputs `.html`. This is a bit inconvenient since the more common form of word documents are `.docx`, `.tex` or `.odt`. However, since python is a popular programming and scripting language, python was chosen to do this project. Why using python leads to processing the documents in `.html`?

Because python package `docx` cannot handle `.docx` with images of equations and subscripts(*). So the best way was to use libre office  to save the input as html and then save the output as docx.

The `.html` input is then imported into python and is read by python easily using package `beautifulsoup`. This also leads to the solution to save those questions into a database (`sqlite`) as html.

The mixing is then done by the `shuffle` function provided in python `random` package.

# Rationale for the `.docx` input format
A sample of the input is attached. 