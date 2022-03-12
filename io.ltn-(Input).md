# Streams

### std::cin()
**Parameters**  

**Return value**  
IStream

**Description**  
Creates an input stream connected to stdin

---

### std::fin(path)
**Parameters**  
path: Path to file as a string

**Return value**  
IStream

**Description**  
Creates a filestream to the specified path

---

### std::strin(str) since v1.2
**Parameters**  
str: String to initialize string stream

**Return value**  
IStream

**Description**  
Creates a new input stringstream

---

### std::read(), std::read_str() since v1.2
**Parameters**  

**Return value**  
String  

**Description**  
Reads a single "word" from stdin. Reads until next white space.  

---

### std::read(stream), std::read_str(stream) since v1.2
**Parameters**  
* stream: an input stream

**Return value**  
String  

**Description**  
Reads a single "word" from passed stream. Reads until next white space.  

--- 

### std::readln()
**Parameters**  

**Return value**  
String  

**Description**  
Reads a single line from stdin.

---

### std::readln(stream)
**Parameters**  
* stream: an input stream

**Return value**  
String  

**Description**  
Reads a single line from stream.

---

### std::read_int()
**Parameters**  

**Return value**  
Int  

**Description**  
Reads a Int from stdin.

---

### std::read_int(stream)
**Parameters**  
* stream: an input stream

**Return value**  
Int  

**Description**  
Reads a Int from stream.

---

### std::read_float()
**Parameters**  

**Return value**  
Float  

**Description**  
Reads a single floating point number from stream.

---

### std::read_float(stream)
**Parameters**  
* stream: an input stream

**Return value**  
Float  

**Description**  
Reads a single floating point number from stream.