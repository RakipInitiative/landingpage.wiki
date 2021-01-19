### Serve HTML
Serve all the initial HTML of the landing page.
* URL: /
* Method: `GET`
* URL Params: None
* Data Params: None
* Success Response:
  - Code: 200
  - Content: HTML
* Error Response: None   
* Sample call:
  ```javascript
  fetch("/")
    .then(response => response.text())
    .then(htmlContent => console.log(htmlContent))
  ```
  
### Download model
Download the model file of the passed model index.
* URL: /download
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: Binary file
* Error Response:
  - Code: 404
  - Content: Not found
* Sample call:
  ```javascript
  fetch("/download/0")
    .then(response => console.log(response))
  ```

### Download toy model
Download a toy model.
* URL: /download_dummy
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: Binary file
* Error Response:
  - Code: 404
  - Content: Not found
* Sample call:
  ```javascript
  fetch("/download_dummy/0")
    .then(response => console.log(response))
  ```

### Download all metadata
Download the metadata of all the models.
* URL: /metadata
* Method: `GET`
* URL Params: None
* Data Params: None
* Success Response:
  - Code: 200
  - Content: JSON array with metadata according to RAKIP.
* Error Response: None
* Sample call:
  ```javascript
  fetch("/metadata")
    .then(response => console.log(response))
  ```

### Download metadata of a model
Download the metadata of a model with the passed index.
* URL: /metadata/{i}
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: JSON metadata according to RAKIP.
* Error Response: None
* Sample call:
  ```javascript
  fetch("/metadata/0")
    .then(response => response.json())
    .then(data => console.log(data))
  ```

### Get a model plot
Get the plot of a model by its id as SVG.
* URL: /image/{i}
* Method: `GET`
* URL Params:
  - **Required**:
    - id=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: SVG string.
* Error Response: None
* Sample call:
  ```javascript
  fetch("/image/RRM2020")
    .then(response => response.text())
    .then(svgString => console.log(svgString))
  ```

### Get a model script
Get the model script of the model at the passed index.
* URL: /modelscript/{i}
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: Model script as text
* Error Response:
  - Code: 404
  - Content: Not found
* Sample call:
  ```javascript
  fetch("/modelscript/0")
    .then(response => response.text())
    .then(modelScript => console.log(modelScript))
  ```

### Get a visualization script
Get the visualization script of the model at the passed index.
* URL: /visualizationscript/{i}
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: Visualization script as text
* Error Response:
  - Code: 404
  - Content: Not found
* Sample call:
  ```javascript
  fetch("/visualizationscript/0")
    .then(response => response.text())
    .then(visualizationScript => console.log(visualizationScript))
  ```

### Execute a model with existing simulation
Execute a model with the simulation at the passed index and get the generated model plot.
* URL: /execute/{i}
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: SVG string.
* Error Response:
  - Code: 404
  - Content: Not found
* Sample call:
  ```javascript
  fetch("/execute/0")
    .then(response => response.text())
    .then(svgString => console.log(svgString))
  ```

### Execute a model with passed simulation
#TODO: Document /execute{i}

### Text search in models
Search a word in the models metadata.
* URL: /search/{term}
* Method: `GET`
* URL Params:
  - **Required**:
    - term=[string]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: Integer array with with the indices of the models with the passed term.
* Error Response: None
* Sample call:
  ```javascript
  fetch("/search/virus")
    .then(response => response.text())
    .then(indices => console.log(indices))
  ```

### Get simulations
Get the existing simulations of the model at the passed index.
* URL: /simulations/{i}
* Method: `GET`
* URL Params:
  - **Required**:
    - i=[integer]
* Data Params: None
* Success Response:
  - Code: 200
  - Content: JSON array with the simulations.
* Error Response:
  - Code: 404
  - Content: Not found
* Sample call:
  ```javascript
   fetch("/simulations/0")
    .then(response => response.text())
    .then(simulations => console.log(simulations))
  ```

### Get the execution time of a model
#TODO:

### Get the upload time of a model
#TODO: