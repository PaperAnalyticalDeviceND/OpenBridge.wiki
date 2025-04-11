# PAD Ontology V2.0
## Card
Below is an updated JSON‑LD example for the get_v2_card_by_id endpoint. This version is aligned with your new PAD ontology and includes details for the card’s metadata, layout, and the resulting Color Barcode. In this example, the card is an instance of `AnalyticalCard`, it references a `Sample`, a `Project`, an operator (`User`), and a `Layout` that includes a bounding box for the Color Barcode. The card “produces” a `ColorBarcode` whose bounding box is defined in the layout.

```json
{
  "@context": {
    "@vocab": "https://pad.crc.nd.edu/ontology#",
    "id": "identifier",
    "creationDate": "hasCreationDate",
    "processedFileLocation": "hasProcessedImage",
    "rawFileLocation": "hasRawImage",
    "cameraUsed": "hasCameraUsed",
    "notes": "hasNotes",
    "sampleId": "hasSampleId",
    "quantity": "hasQuantity",
    "sample": "hasSample",
    "project": "belongsToProject",
    "operator": "performedBy",
    "layout": "hasLayout",
    "producesColorBarcode": "producesColorBarcode",
    "barcodeBoundingBox": "hasBarcodeBoundingBox",
    "description": "rdfs:comment"
  },
  "@type": "AnalyticalCard",
  "id": 42,
  "creationDate": "2024-03-09T08:00:00Z",
  "processedFileLocation": "https://pad.crc.nd.edu/path/to/processed_image.png",
  "rawFileLocation": "https://pad.crc.nd.edu/path/to/raw_image.jpg",
  "cameraUsed": "Nikon D3500",
  "notes": "The card was processed with no error.",
  "sampleId": "S1234",
  "quantity": 75.0,
  "sample": {
    "@type": "Sample",
    "drug": "Diethylcarbamazine"
  },
  "project": {
    "@type": "Project",
    "projectName": "Drug Identification Project",
    "annotation": "Standard test for multiple drugs using PAD technology"
  },
  "operator": {
    "@type": "User",
    "userName": "JohnDoe"
  },
  "layout": {
    "@type": "Layout",
    "layoutMatrix": "Standard 12-lane layout",
    "hasBarcodeBoundingBox": {
      "@type": "BoundingBox",
      "coordinates": [
        { "x": 71, "y": 359 },
        { "x": 707, "y": 849 }
      ]
    }
  },
  "producesColorBarcode": {
    "@type": "ColorBarcode",
    "barcodeBoundingBox": {
      "@type": "BoundingBox",
      "coordinates": [
        { "x": 71, "y": 359 },
        { "x": 707, "y": 849 }
      ]
    }
  },
  "description": "This PAD Analytical Card is a 3\" x 4\" chromatography card with 12 lanes. A swipe line separates the card, and reagents pre-applied below this line react with the drug sample to generate a unique Color Barcode. The layout defines key regions, including the barcode bounding box used for image rectification and subsequent analysis by neural networks. The card is associated with a project and operator, and its metadata includes details on sample, test, and processing."
}
```

### Explanation
* @context:
Maps keys (such as id, creationDate, etc.) to your ontology’s properties based at https://pad.crc.nd.edu/ontology#.
* @type:
Specifies that this object is an AnalyticalCard.
* Properties:
  * Basic metadata: id, creationDate, image locations, camera, notes, sample ID, and quantity.
  * sample: An embedded object of type Sample that includes the drug being tested.
  * project: An embedded object of type Project with project details.
  * operator: Represents the user who processed the card.
  * layout: Contains layout details, including a layoutMatrix and a bounding box (hasBarcodeBoundingBox) that delineates the Color Barcode area.
  * producesColorBarcode: Represents the outcome of the card processing—a ColorBarcode that uses the same bounding box coordinates.
  * description: A human‑readable summary that provides rich contextual information about the card’s structure and operation.

This JSON‑LD structure is designed to be semantically rich, making it easier for LLMs like Claude to understand the underlying domain concepts and relationships within your PAD ecosystem.

## Project
Below is an updated JSON‑LD example for a `Project`, compliant with the new PAD ontology. This version incorporates your updated details—including a list of expected concentrations—and maps each field to the corresponding ontology properties.

```json
{
  "@context": {
    "@vocab": "https://pad.crc.nd.edu/ontology#",
    "projectName": "hasProjectName",
    "annotation": "hasAnnotation",
    "testName": "hasTestType",
    "sampleNames": "hasSample",
    "neutralFilter": "hasNeutralFilter",
    "concentrations": "hasConcentrations",
    "projectNotes": "hasProjectNotes",
    "operator": "performedBy",
    "cards": "hasCard",
    "description": "rdfs:comment"
  },
  "@type": "Project",
  "projectName": "Drug Identification Project",
  "annotation": "Standard test for multiple drugs using PAD technology",
  "testName": "Standard PAD Test",
  "sampleNames": [
    {
      "@type": "Sample",
      "drug": "Diethylcarbamazine"
    },
    {
      "@type": "Sample",
      "drug": "Cocaine"
    }
  ],
  "neutralFilter": "lactose",
  "concentrations": [20, 50, 80, 100],
  "projectNotes": "This project organizes PAD cards by specifying which drug samples are analyzed, the layout used, and the expected concentrations. Cards produced under this project provide critical data for training and evaluating neural networks for drug identification.",
  "operator": {
    "@type": "User",
    "userName": "JohnDoe"
  },
  "description": "This project groups PAD cards for drug testing, detailing the analyzed samples, applied test method, and expected concentration levels (20%, 50%, 80%, 100%). It also records project annotations and operator information, serving as the basis for training and validating neural network models in drug identification."
}
```

### Explanation
* @context:
Maps keys (e.g., projectName, annotation, concentrations) to your PAD ontology properties hosted at https://pad.crc.nd.edu/ontology#.
* @type:
Specifies that this object is of type Project.
* Attributes:
  * projectName, annotation, testName: Provide the core identity and purpose of the project.
  * sampleNames: An array of Sample objects (each with a drug property) that are being analyzed.
  * neutralFilter: Indicates the neutral substance used.
  * concentrations: An array of expected concentrations (in percentages).
  * projectNotes: Additional context regarding the organization and purpose of the project.
  * operator: A User object representing the project owner or operator.
  * description: A human‑readable summary that captures the semantic significance of the project within the PAD ecosystem.

This JSON‑LD response provides both a machine‑readable semantic structure and a human‑readable summary, enabling LLMs like Claude to understand the context and details of your PAD project more effectively.

## Neural Networks
Below is an updated JSON‑LD example for a Neural Network, now aligned with the revised PAD ontology. This example includes all the key properties from your ontology, and it also incorporates the concept of a Color Barcode via its bounding box (which represents the area where the chemical reaction produces the Color Barcode on the PAD card).

```json
{
  "@context": {
    "@vocab": "https://pad.crc.nd.edu/ontology#",
    "network_id": "identifier",
    "name": "hasName",
    "drugs": "hasDrugs",
    "drugSize": "hasDrugSize",
    "labels": "hasLabels",
    "lanesExcluded": "hasLanesExcluded",
    "weightsLocation": "hasWeightsLocation",
    "layoutType": "hasLayoutType",
    "imageProperties": "hasImageProperties",
    "SHA256": "hasSHA256",
    "colorBarcodeBoundingBox": "analyzesColorBarcode",
    "description": "rdfs:comment"
  },
  "@type": "NeuralNetwork",
  "network_id": 1,
  "name": "PAD Neural Network Model v2",
  "drugs": [
    "Diethylcarbamazine",
    "Cocaine"
  ],
  "drugSize": 5,
  "labels": [
    "Positive",
    "Negative"
  ],
  "lanesExcluded": "Lane 3, Lane 10",
  "weightsLocation": "https://pad.crc.nd.edu/path/to/weights_file.bin",
  "layoutType": "Standard 12-lane layout",
  "imageProperties": "730x1220, RGB",
  "SHA256": "abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890",
  "colorBarcodeBoundingBox": {
    "@type": "BoundingBox",
    "coordinates": [
      { "x": 71, "y": 359 },
      { "x": 707, "y": 849 }
    ]
  },
  "description": "This neural network model is trained on images from PAD cards—3″ x 4″ chromatography cards with 12 lanes—to analyze the unique Color Barcode produced when a drug sample reacts with pre-applied reagents. The model processes RGB images (730x1220) using a standard layout, while excluding lanes 3 and 10. Trained weights are stored at a specified URL, and the network classifies the drug sample as either 'Positive' or 'Negative' for the presence of the target substance."
}
```

### Explanation
* @context:
Establishes the mapping of keys to your PAD ontology properties hosted at https://pad.crc.nd.edu/ontology#.
For instance, "colorBarcodeBoundingBox" is mapped to the property "analyzesColorBarcode".
* @type:
Specifies that this object is of type NeuralNetwork.
* Properties:
  * network_id, name, drugs, drugSize, labels, lanesExcluded, weightsLocation, layoutType, imageProperties, SHA256:
These provide technical details about the neural network.
  * colorBarcodeBoundingBox:
An embedded object of type BoundingBox that defines the region where the Color Barcode is generated.
  * description:
A comprehensive summary that explains the role of the neural network within the PAD ecosystem—highlighting how it analyzes the Color Barcode produced on the PAD card and classifies drug samples.

This JSON‑LD structure provides both machine‑readable semantic data and a human‑readable summary, making it easier for LLMs like Claude to understand the domain context and technical details of your PAD neural network model.

---

## Combined format
```json
{
  "success": true,
  "data": {
    "@context": {
      "@vocab": "https://pad.crc.nd.edu/ontology#",
      "id": "identifier",
      "sample": "hasSample",
      "test": "hasTestType",
      "notes": "hasNotes",
      "processedFileLocation": "hasProcessedImage"
    },
    "@type": "AnalyticalCard",
    "id": 42,
    "sample": {
      "@type": "Sample",
      "name": "Drug X"
    },
    "test": {
      "@type": "TestType",
      "name": "Drug Identification v2"
    },
    "notes": "The card was processed successfully.",
    "processedFileLocation": "https://pad.crc.nd.edu/path/to/processed_image.png",
    "description": "This PAD card is a chromatography test strip with 12 lanes and a swipe line for drug application. The resulting Color Barcode is analyzed by neural networks for drug identification."
  },
  "error": "",
  "summary": "Retrieved 1 PAD card (ID 42) showing that Drug X was analyzed using a standard 12-lane chromatography layout. The card's image has been successfully processed and is available for further analysis."
}
```

