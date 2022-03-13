### std::mersenne()
since 1.3  
**Parameters**  

**Return value**  
RandomEngine  

**Description**  
Creates a new mersenne twister RandomEngine. The engine is initilized with a random seed.

--- 

### std::seed(rng)
since 1.3  
**Parameters**  
* rng: RandomEngine

**Return value**  
null  

**Description**  
Seeds rng with a random seed

--- 

### std::seed(rng, seed)
since 1.3  
**Parameters**  
* rng: RandomEngine
* seed: Int

**Return value**  
null  

**Description**  
Seeds rng with a the passed seed

--- 

### std::rand(rng)
since 1.3  
**Parameters**  
* rng: RandomEngine

**Return value**  
Int  

**Description**  
Return a random 64-Bit integer 