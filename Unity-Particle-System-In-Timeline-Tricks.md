1.Get a Particle System's children particles in GrapStart, then simulate all these particles, but you will lose these partcles in certain cases. 

2.When a same particle prefab is instatiated, when the second instance works it may "grab" the first one's particle.

3.So instead you should get all the instance's partcles when every simulate them. though this definately leads to low performance.