Welcome to the isometric-city-generator-ruby wiki!

TODO:

* Move Perlin & City specific methods into own class from IsometricFactory
* PerlinFactory < IsometricFactory
* CityFactory < IsometricFactory
* get_perlin_noise(x,y) = (@perlin_noise[x * PERLIN_STEP, y * PERLIN_STEP] + 1.0)/2.0 @ line 55
* IsometricFactory#initialize should put seed into Perlin::Generator @ line 17