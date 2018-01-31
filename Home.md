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