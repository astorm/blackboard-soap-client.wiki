    //create a top level "master" client
    $client = new \Pulsestorm\Blackboard\Soap\Client($blackboard_url);
    
    //use the master client to fetch the specific 
    //blackbaord API client you're after    
    $client_announcement = $client->getAnnouncement();

    $client_calendar = $client->getCalendar();

    $client_content = $client->getContent();

    $client_context = $client->getContext();

    $client_course = $client->getCourse();

    $client_course_membership = $client->getCourseMembership();

    $client_gradebook = $client->getGradebook();

    $client_notification_distributor_operations = $client->getNotificationDistributorOperations();

    $client_user = $client->getUser();

    $client_util = $client->getUtil();