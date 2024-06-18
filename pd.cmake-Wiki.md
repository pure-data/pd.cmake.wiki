
# Adding Extra Files

To add files to the external you must use the function `pd_add_datafile`. For example:

``` cmake
pd_add_external(simple simple/simple.cpp) 
pd_add_datafile(simple simple/simple-help.pd)
```
Copies the `simple-help.pd` to the `PDLIBDIR` if `PD_INSTALL_LIBS` is `True`. 

# Variables

- `PD_CMAKE_PATH`: Define the `PATH` where is located _pd.cmake_.
- `PD_SOURCES_PATH`: Define the `PATH` where is located `m_pd.h`.
- `PDLIBDIR`: Define the `PATH` where the externals should be installed.
- `PDBINDIR`: Define the `PATH` where is located `pd.dll` or `pd64.dll` (Just for Windows).
- `PD_FLOATSIZE`: Define the float size (32 or 64).
- `PD_INSTALL_LIBS`: Define if we must install the externals in `PDLIBDIR` or not (True or False).
- `PD_ENABLE_TILDE_TARGET_WARNING`: Enable/Disable a warning when using target name with `~`. `pd.cmake` automatically replaces `~` with `_tilde` but it keeps the default warning because, if you do something like this:

``` cmake
pd_add_external(myfft~ fft~/fft~.cpp)
target_link_libraries(myfft~ PRIVATE fftw3f)
```
This will not work, the correct is something like this:

``` cmake
pd_add_external(myfft~ fft~/fft~.cpp TARGET myfft_tilde)
target_link_libraries(myfft_tilde PRIVATE fftw3f)
```

# Emscripten

You can also use `pd.cmake` to compile the objects as STATIC libraries. This allows the use of the libraries with emscripten that allows the use of externals in Web Browsers.

# Github Actions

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
