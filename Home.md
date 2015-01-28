Welcome to the isometric-city-generator-ruby wiki!

TODO:

* Fix rotation
* Make rotation tests
* Fix building colors (get_perlin_value is bugged, maybe some sort of key can be used to get more unique values)
* get_perlin_value_key(x, y, key) => get_perlin_value(x, y) % key.to_i
* Add update_input method into game.rb, will include all input related updates
* Make get_view_ranges less gross
* Make VIEWS circular and not a hash
* Features
  * get_features(x, y, z) => returns {:north => :feature, :south => :feature, :east => :feature, :west => :feature}

