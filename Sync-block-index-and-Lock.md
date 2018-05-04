### Sync Block Index and Lock
This index has multiple purposes: 
* As implied by its name it is used for synchronization, whenever the "lock" keyword is used;
* It is also used as the default hash code for Object.GetHashCode() (does not provide the best distribution properties for a hash code, but it meets the minimum requirements for a hash code for reference equality);
* AFAIK sync block index also used  for marking phase of the GC﻿ (https://www.youtube.com/watch?v=iz25OQdRdaE);

### Lock
* C# Basic Thread Synchronization: https://www.youtube.com/watch?v=Q1sRKlzsXTE
