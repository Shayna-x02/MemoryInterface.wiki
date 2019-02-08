### Window handle from window title
This method finds the first window with a matching title, and returns a new [HWND](https://docs.microsoft.com/en-us/cpp/mfc/relationship-between-a-cpp-window-object-and-an-hwnd?view=vs-2017) window handle to that window. 

1. **char\*:** The title of the window.

```cpp
HWND__* hwnd_fromtitle(char* title) const;
```

***

### Process ID from window handle
This method fetches the process ID from the parent process of a window handle.

1. **HWND__\*:** A handle to the window.

```cpp
uint16_t processid_fromhwnd(HWND__* window_handle) const;
```

*** 

### Process ID from image name
This method finds the first process with a matching image / executable name, and returns its process ID.

1. **char\*:** The name of the process image.

```cpp
uint16_t processid_fromimage(char* target_image) const;
```

*** 

### Module base address from module name and process ID
This method finds the base address of a module within a process, using the module name and process ID as parameters.

1. **char\*:** The name of the module.
2. **uint16_t:** The process ID of the process.

```cpp
address_t module_address(char* target_module, uint16_t process_id) const;
```

***

### Process handle from process ID
This creates a new handle to a process using its process ID. By default the access flag is PROCESS_ALL_ACCESS, which is required if you plan on reading and writing to the memory of that process.

1. **uint16_t:** The process ID used to create the new process handle.
2. *uint32_t:* The process access flag, determining the permission level of the handle.

```cpp
void* processhandle_frompid(uint16_t process_id, uint32_t access=PROCESS_ALL_ACCESS) const;
```

***

### Pointer chain resolver
This method follows a chain of pointers, returning the last address. With a chain of pointers, I'm referring to the concept of having one static virtual memory address that does not change between restarts of a process. Said address being shifted by a fixed offset to lead to another address, which is another pointer, pointing to another address that when shifted leads to another pointer. This is also known as [multiple indirection](https://www.tutorialspoint.com/cplusplus/cpp_pointer_to_pointer.htm). 

1. **address_t:** The static address to start off from.
2. **address_t:** The module address that will be used to offset the starting address.
3. **std::vector<address_t>:** The list of offsets that will be applied to the starting address.
4. **void\*:** A handle to the process in which the memory resides.

```cpp
address_t pointer_chain_resolve(address_t starting_address, address_t module_offset, std::vector<address_t> offsets, void* process_handle) const;
```

***

### Read integral data
This reads an integral value from a memory address within a process, specified by the process handle. 

- **\<T\>:** The type of data at the memory address.

1. **address_t:** The virtual memory address that should be read from.
2. **void\*:** A handle to the process to read the memory from.
```cpp
template<typename T>
T read_address_integral(address_t address, void* process_handle) const;
```

### Write integral data
This writes an integral value to a memory address within a process, specified by the process handle.

- **\<T\>:** The type of data at the memory address.

1. **address_t:** The virtual memory address that should be written to.
2. **T:** The integral data itself that will be written.
3. **void\*:** A handle to the process to write the memory to.
```cpp
template<typename T>
void write_address_integral(address_t address, T data, void* process_handle) const;
```

*** 

### Read cstring
This reads a null terminated cstring at a specific memory address, and returns a constructed std::string.

1. **address_t:** The starting address of the cstring to read.
2. **void\*:** A handle to the process in which to read the memory from.

```cpp
std::string read_address_cstring(address_t address, void* process_handle) const;
```

***

### Write cstring 
This writes a std::string in cstring format at a specific memory address.

1. **address_t:** The starting address of the new cstring.
2. **std::string** The std::string that will be converted and written as a cstring.
3. **void\*:** A handle to the process in which to write the memory to.

```cpp
void write_address_cstring(address_t address, std::string string, void* process_handle) const;
```