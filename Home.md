Welcome to the pd.cmake wiki!

## Cross Compilation

## Emscripten

## Github Actions


**1. Create Necessary Folders:**

   - Navigate to your Library Folder.
   - Create a new folder named `.github`.
   - Within `.github`, create another folder named `workflows`.

**2. Download Example File:**
   - Download the provided example file from this link [here](https://raw.githubusercontent.com/pure-data/pd.cmake/main/.github/workflows/c-cpp.yml).
   - Paste the downloaded file into the workflows folder you just created.

**3. Modify Variables:**
   - Open the downloaded file.
   - Find the variable `LIBNAME` on line 09.
   - Replace `simple` with the name of your library.

**4. Commit and Upload:**
   - Commit the changes to your repository on GitHub.

**5. Run Workflow:**
   - Go to the Actions tab on your GitHub repository page.
   - Look for an action called `C/C++ CI` (if you don't change the name).
   - Click on it, then click Run workflow.
   - Wait for the workflow to complete.

**6. Download Result:**
   - After the workflow has finished running, refresh the page.
   - Look for a new item, usually titled with the last commit message.
   - If you see a blue checkbox, click on it.
   - Scroll down and locate a file named `yourlibname-ALL-binaries`.
   - Download this file.

If the workflow fails (you see a red `x` instead of a checkbox), you'll need to debug. You can seek help in the issues section of the `pd.cmake` repository.

If you use `fftw3` in your object or anything else, you must install it. There are indications in the `c-cpp.yml` where you add your required libraries. For Windows, it is preferable to use `mingw64`.
