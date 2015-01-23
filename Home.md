Welcome to the isometric-city-generator-ruby wiki!

TODO:

* Move Perlin specifics out of IsometricFactory
* CityFactory < PerlinFactory
* Add rotation
  * views = west_south, north_west, east_north, south_east
  * cardinal directions
    * north = Y..0
    * south = 0..Y
    * east = X..0
    * west = 0..X
  * rotate features
  * view.to_s.split('_').map! {|x| x.to_sym}
* Features
  * get_features(x, y, z) => returns {:north => :feature, :south => :feature, :east => :feature, :west => :features}
  * get_perlin_value(x, y, z)

