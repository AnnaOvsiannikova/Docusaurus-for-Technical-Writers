## Summary

This is an educational API example for the Docusaurus for Technical Writers project.
The API describes a catalogue of documentation records. Each record has an ID, a title, and a topic type.
The API has two endpoints:

- `GET /documents` — get a list of documents.
- `GET /documents/{documentId}` — get one document by ID.

This is not an official Docusaurus API. All response examples are sample data, not live results.

## OpenAPI Description
<img width="2159" height="732" alt="image" src="https://github.com/user-attachments/assets/cf8f4e5a-560c-48cf-b0ab-26ea23a2b0e9" />

The full API description is shown below.

```yaml
openapi: 3.0.3

info:
  title: Documentation Catalogue API
  version: 1.0.0
  description: |
    An educational API example for the Docusaurus for Technical Writers project.

    This API describes a catalogue of documentation records.
    Each record has an ID, a title, and a topic type.

    This is not an official Docusaurus API.
    No working server is provided.
    Response examples are sample data, not live results.

tags:
  - name: Documents
    description: Read documentation records.

paths:
  /documents:
    get:
      tags:
        - Documents
      summary: Get all documents
      description: |
        Returns a list of document records.
        If the catalogue is empty, returns an empty list.
        No parameters are required.
      operationId: listDocuments
      responses:
        '200':
          description: The list of documents was returned.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Document'
              examples:
                documents:
                  summary: A catalogue with two documents
                  value:
                    - id: doc-001
                      title: What Is Docusaurus?
                      type: concept
                    - id: doc-002
                      title: Create a Docusaurus Site
                      type: task
                emptyCatalogue:
                  summary: An empty catalogue
                  value: []
        '500':
          description: The server could not return the documents.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                code: INTERNAL_ERROR
                message: The documents could not be loaded.

  /documents/{documentId}:
    get:
      tags:
        - Documents
      summary: Get one document
      description: |
        Returns one document record with the given ID.
        Returns an error if the document does not exist.
      operationId: getDocument
      parameters:
        - name: documentId
          in: path
          required: true
          description: The ID of the document to return.
          schema:
            type: string
          example: doc-001
      responses:
        '200':
          description: The document was found.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Document'
              example:
                id: doc-001
                title: What Is Docusaurus?
                type: concept
        '404':
          description: No document with this ID was found.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                code: DOCUMENT_NOT_FOUND
                message: No document with ID doc-999 was found.
        '500':
          description: The server could not return the document.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                code: INTERNAL_ERROR
                message: The document could not be loaded.

components:
  schemas:
    Document:
      type: object
      description: A record for one documentation topic.
      required:
        - id
        - title
        - type
      properties:
        id:
          type: string
          description: The unique ID of the document.
          example: doc-001
        title:
          type: string
          description: The title of the document.
          example: What Is Docusaurus?
        type:
          type: string
          description: The topic type of the document.
          enum:
            - concept
            - task
            - reference
          example: concept

    Error:
      type: object
      description: Details about an unsuccessful request.
      required:
        - code
        - message
      properties:
        code:
          type: string
          description: A short code that identifies the error.
          example: DOCUMENT_NOT_FOUND
        message:
          type: string
          description: A short explanation of the error.
          example: No document with ID doc-999 was found.
```
