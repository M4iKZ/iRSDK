# iRacing SDK (iRSDK)

This repository contains the iRacing SDK for developing applications that interface with iRacing simulation software.

## Building with CMake

### Prerequisites

- CMake 3.15 or higher
- Visual Studio 2017 or later (for Windows)
- C++ compiler with C++11 support

### Build Instructions

#### Windows (PowerShell)

1. **Clone the repository**
   ```powershell
   git clone https://github.com/M4iKZ/iRSDK.git iRSDK/source
   cd iRSDK/source
   ```
   
   Or if you already have the repository, navigate to it:
   ```powershell
   cd path\to\iRSDK
   ```

2. **Create and navigate to the build directory**
   ```powershell
   mkdir build
   cd build
   ```

3. **Configure the project with CMake**
   ```powershell
   cmake ../source -DCMAKE_INSTALL_PREFIX=../install
   ```

4. **Build the project**
   
   For Debug configuration:
   ```powershell
   cmake --build . --config Debug
   ```
   
   For Release configuration:
   ```powershell
   cmake --build . --config Release
   ```

5. **Install the project**
   
   For Debug configuration:
   ```powershell
   cmake --install . --config Debug
   ```
   
   For Release configuration:
   ```powershell
   cmake --install . --config Release
   ```

### Directory Structure

After building and installing, your directory structure will be:

```
iRSDK/
├── source/          # Source code
├── build/           # Build output (generated)
│   ├── bin/        # Built executables
│   └── lib/        # Built libraries
└── install/         # Installation output (generated)
    ├── bin/        # Installed executables
    ├── include/    # Header files
    └── lib/        # Installed libraries
```

### Components

The SDK includes:

- **irsdk_client**: Client library for accessing iRacing telemetry data
- **irsdk_utils**: Utility library with YAML parser and helper functions
- **irsdk_server**: Server executable for hosting telemetry data
- **Examples**: Various example programs demonstrating SDK usage
  - `irsdk_csv2ibt`: Convert CSV to IBT format
  - `irsdk_dumpSetup`: Dump setup information
  - `irsdk_ffbforce`: Force feedback testing
  - `irsdk_ir2ad`: iRacing to Arduino/Serial adapter
  - `irsdk_lapTiming`: Lap timing example
  - `irsdk_msgtest`: Message testing utility
  - `irsdk_readtest`: Read test utility
  - `irsdk_writetest`: Write test utility

### Cleaning Build Files

To clean and rebuild from scratch:

```powershell
# Remove build directory
Remove-Item -Path build -Recurse -Force

# Remove install directory
Remove-Item -Path install -Recurse -Force

# Rebuild
mkdir build; cd build; cmake ../source -DCMAKE_INSTALL_PREFIX=../install; cmake --build . --config Release; cmake --install . --config Release; cd ..
```

## Usage

After installation, the compiled libraries and executables will be in the `install` directory. Include the header files from `install/include` and link against the libraries in `install/lib` when building your applications.

## License

Please refer to the license information provided with the iRacing SDK.
