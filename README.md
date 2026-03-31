1. **Install "Marp for VS Code" extension**
2. **Install Marp Cli**
   ```bash
   npm install -g @marp-team/marp-cli
   ```
3. **Create markdown file for pptx**

   ````text
    ---
    marp: true
    theme: default
    paginate: true
    style: |
      * {
        box-sizing: border-box;
      }
      /* Slide container */
      section {
        background-color: #fff;
        font-family: 'Times New Roman', Times, serif;
        font-size: 28pt;
        color: black;
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        padding: 0;
        padding-bottom: 10pt;
      }

      /* Heading banner */
      section h1 {
        background-color: rgb(25, 107, 36);
        color: white;
        font-family: 'Times New Roman', Times, serif;
        font-size: 44pt;
        margin: 0;
        padding: 8pt;
        text-align: center;
        width: 100%;
      }

      /* Body content fills remaining space */
      section p,
      section ul,
      section ol,
      section pre {
        font-family: 'Times New Roman', Times, serif;
        font-size: 28pt;
        color: black;
        margin: 0;
      }

      section ul, section ol {
        text-align: left;
        list-style: inside;
        padding: 0;
      }

      li::marker {
        margin-right: 10pt;
        content: "•  ";
      }

      section pre {
        font-size: 20pt;
      }

      section::after {
        bottom: 5px;
      }

      h1 {
        margin-bottom: 10pt;
      }

      h1 ~ * {
        margin: 0 10pt;
      }

      /* Title slide - no green banner */
      section.title-slide {
        justify-content: center;
        align-items: center;
        padding: 40pt 100pt;
      }

      section.title-slide h1 {
        background-color: transparent;
        color: black;
        font-size: 60pt;
        font-weight: bold;
        text-align: center;
        padding: 0;
        margin-bottom: 30pt;
      }

      section.title-slide p {
        text-align: right;
        font-size: 28pt;
        width: 100%;
        margin: 0;
        line-height: 1.6;
      }

      section p:has(img) {
        display: flex;
        justify-content: center;
        align-items: center;
        flex: 1 1 0;
        min-height: 0;
        margin: 0;
      }

      img {
        max-width: 100%;
        max-height: 100%;
        object-fit: contain;
      }

      marp-pre {
        margin: 10pt;
      }
    ---

    <!-- _class: title-slide -->

    # Building Scalable Web APIs

    A Guide to REST Architecture
    By Author Name

    ---

    # Key Objectives

    - Understanding the Request-Response Cycle.
    - Implementing Multipart/Form-Data handling.
    - Optimizing Database Queries for performance.
    - Ensuring Cross-Origin Resource Sharing (CORS) security.

    ---

    # Backend Implementation

    Here is a sample code block for a Django-based view:

    ```python
    from rest_framework.views import APIView
    from rest_framework.response import Response

    class HealthCheck(APIView):
        def get(self, request):
            return Response({"status": "active"})
    ```

    ![Image Title](test.webp)

    some text after wards

    some text after wards

    ---

    # Max line and char

    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000
    - 00000000000000000000000000000000000000000000000000000000000000000

    ---

    # Max line and char without bullet

    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
    0000000000000000000000000000000000000000000000000000000000000000000
   ````

4. **Preview slide in watch mode**

   ```bash
    marp -w -p file_name.md
   ```

5. **For Slide specific styles**

   ```text
   ---

   <style scoped>
     p, ul, ol, pre {
       font-size: 20pt; /* Reduced from 28pt */
     }
   </style>

   # Backend Implementation
   ... your long content here ...
   ```
