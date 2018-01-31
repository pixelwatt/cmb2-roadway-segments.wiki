## Adding a field

Basic Usage:

    $cmb_map->add_field( array(    
        'name' => 'Segment',  
        'desc' => '',   
        'id' => $prefix . 'location',   
        'type' => 'snapmap',   
    ) ); 


To disable polyline drawing, set the "limit_drawing" argument:

    $cmb_map->add_field( array(    
        'name' => 'Segment',  
        'desc' => '',   
        'id' => $prefix . 'location',   
        'limit_drawing' => true, 
        'type' => 'snapmap',   
    ) ); 

To disable roadway snapping for polylines, set the "disable_snap" argument:

    $cmb_map->add_field( array(    
        'name' => 'Segment',  
        'desc' => '',   
        'id' => $prefix . 'location',   
        'disable_snap' => true, 
        'type' => 'snapmap',   
    ) ); 

## Displaying A Map (Shortcode Option)

To display a map in post content, use the `[snapmap]` shortcode. The shortcode will only show a map that has been added to the same post.

### Arguments:
* width: Specify a width for the map (defaults to 100%)_
* height: Specify a height for the map (defaults to 400px)_
* zoom: Specify the map zoom level to start on (defaults to 16)_

