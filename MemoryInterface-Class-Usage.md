You may of course use this class and its code however you like. However there is a **intended** way to use this class which is primarily based on my personal structure. The class itself is built to compliment said structure.

***

1. Create a new class, and publicly inherit from the MemoryInterface abstract class present in `imemory.hh`

2. Promote your new sub-class by overriding the pure virtual method in the super-class. You can do this by placing the following code in the protected region of your sub-class - `virtual void ABSTRACT() const {}` 

3. Use the `address_t` type to define any memory addresses that will be used more than once throughout the sub-class. Do so in the protected region unless you have a reason to do otherwise. This type equates to either an unsigned 32, or 64 bit integer depending on the target architecture.

4. Keep a handle to the process in the form of a `void*` in the protected region.

5. Place all of your initialization code in the constructor. This includes the creation of a new handle, the assignment of memory addresses, the discovery of process IDs, etc. 

6. If you want to read and write to addresses from outside the class, make public **const** read and write methods to do so.
***

If you've followed the above guidelines, you should end up with a class that looks somewhat similar to this example class.

_Ideally, separate the declarations and definitions into their respective header and source files. This wasn't done for the sake of compactness._

```cpp 
class GameHack : public MemoryInterface {
protected:
	virtual void ABSTRACT() const {} // Override the pure virtual method in the super-class.

	uint16_t pid;		// Process ID of example game process.
	void* handle;		// Handle to example game process.
		
	address_t module;	// The start address of the module with the values we want to access.
					
	address_t health;	// Example game's "health" value address.
	address_t money;	// Example game's "money" value address.
	address_t magic;	// Example game's "magic" value address.

public:
	
	/* Read/write methods for the health address. One returns the value, the other overwrites it. */
	double read_health() const { 
		return read_address_integral<double>(this->health, this->handle); 
	}
	
	void write_health(double value) const { 
		write_address_integral<double>(this->health, value, this->handle); 
	}
	
	
	/* Read/write methods for the money address. One returns the value, the other overwrites it. */
	int read_money() const {
		return read_address_integral<int>(this->money, this->handle);
	}
	
	void write_money(int value) const {
		write_address_integral<int>(this->money, value, this_handle);
	}

	/* Read/write methods for the magic address. One returns the value, the other overwrites it. */
	char read_magic() const {
		return read_address_integral<char>(this->money, this->handle);
	}
	
	void write_magic(char value) const {
		write_address_integral<char>(this->money, value, this->handle);
	}


	GameHack() {		
		/* Find the process ID of the process using the image name */
		this->pid = processid_fromimage((char*)"example-game.exe");
		
		/* Creates a new handle to the process using the process ID */
		this->handle = processhandle_frompid(this->pid);
		
		/* Finds the module start address using the module name and process ID of the parent process */
		this->module = module_address((char*)"example-engine.dll"), this->pid);
		
		/* Resolves the pointer chain for the health, money, and magic addresses respectively */
		this->health = pointer_chain_resolve(0x003A73F2, this->module, {0x10, 0x1B, 0x12D, 0x15C}, this->handle);
		this->money  = pointer_chain_resolve(0x00384F02, this->module, {0x05, 0x53, 0xB3C, 0x3A2}, this->handle);		
		this->magic  = pointer_chain_resolve(0x0103CB38, this->module, {0x24, 0xF7, 0x234, 0x122}, this->handle);		
	}
};
```