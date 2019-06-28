### Classes to Start with
We will not be converting them in this order (see below)
- NA62Analysis::manip::TermManip         
- NA62Analysis::Analyzer                  
- NA62Analysis::CounterHandler             
- NA62Analysis::EventFraction             
- NA62Analysis::MCSimple                  
- NA62Analysis::NeuralNetwork              
- NA62Analysis::ParticleInterface       
- NA62Analysis::ParticleTree          
- NA62Analysis::StringBalancedTable       
- NA62Analysis::StringTable              
- NA62Analysis::UserMethods          
- NA62Analysis::Verbose 

What we want to be able to do is have a good way to test everything. To test things correctly, what we must do is find a way to run each method individually, create an output, and test if the Python and C++ outputs are identical. 