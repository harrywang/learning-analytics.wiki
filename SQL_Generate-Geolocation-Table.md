Generate Geolocation

    SELECT 
           r.user_id, db.country, db.stateprov, db.city
    FROM
           requests r
    LEFT JOIN 
           dbip_lookup db ON SUBSTRING_INDEX( r.remote_ip , '.', 1 ) = db.class_a
    WHERE 
           r.course_id IS NOT NULL 
           AND r.user_id IS NOT NULL
           AND r.remote_ip IS NOT NULL
           AND inet_aton(r.remote_ip) BETWEEN db.ip_start_int AND db.ip_end_int;
    