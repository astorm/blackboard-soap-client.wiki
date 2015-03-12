Once you've [registered a proxy tool](https://github.com/astorm/blackboard-soap-client/wiki/Register-A-Tool) and [generated a session id and logged in](https://github.com/astorm/blackboard-soap-client/wiki/Login-Using-a-Registered-Tool), you're ready to call a Blackboard method. 

Blackboard's SOAP API is actually multiple SOAP APIs. Our library allows you to fetch a client for each one. 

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

In our earlier examples we were using the "Context" API because this is where Blackboard defines the `registerTool`, `initialize` and `loginTool` methods.  

For example, if you wanted to get a list of defined Blackbaord Datasources, you'd use the `getDataSources` method on the "Util" API

    $blackboard_url = 'https://examples.blackboard.com';
    $client = new \Pulsestorm\Blackboard\Soap\Client($blackboard_url);
    $session_id     = $client_context->initialize();

    //once you have a session ID, you can login
    $result = $client_context->loginTool($session_id, $shared_secret, 
        $client_vendor_id, $client_program_id, null, $expected_life_seconds);

    $sources = $client_util->getDataSources($session_id);
    var_dump($sources);

The `session_id` will always be the first parameter of the API method. 

If you're looking for a specific Blackboard method, each client class contains a method definition.  For example, the above `getDataSources` method is found here

    #File: src/Pulsestorm/Blackboard/Soap/Util.php
    public function getDataSources($session_id,  $ids=null)
    {
        //...
    }

Some methods will have object parameters.  For example, the `getCourse` method 

    #File: src/Pulsestorm/Blackboard/Soap/Course.php
    namespace Pulsestorm\Blackboard\Soap;
    //...
    public function getCourse($session_id, Parameters\Course\CourseFilter $filter=null)

expects you to pass in a course filter object.  Whenever possible, our library includes a type hint for these parameters.  For example, the above type hint is `Pulsestorm\Blackboard\Soap\Parameters\Course\CourseFilter`.  If you open up the definition of this parameter class you'll find the sort of properties Blackboard expects to find in a course filter.

    #File: src/Pulsestorm/Blackboard/Soap/Parameters/Course/CourseFilter.php
    //...
    //start soap data
    public $available;
    public $batchUids;
    public $categoryIds;
    public $courseIds;
    public $courseTemplates;
    public $dataSourceIds;
    public $expansionData;
    public $filterType;
    public $ids;
    public $searchDate;
    public $searchDateOperator;
    public $searchKey;
    public $searchOperator;
    public $searchValue;
    public $sourceBatchUids;
    public $userIds;
    //end soap data    
    //...

Unfortunately, while the WSDL allows us to generate these parameter classes, it does not always provide the context you'll need to use them.  However, this does give you a fighting chance to understand the <s>cryptic</s> [automatically generated and Google-able documentation](http://library.blackboard.com/ref/fd8c40a0-f670-4c48-9e02-c5d84e61eda7/blackboard/ws/course/CourseFilter.html) you'll find online.  

Here's an example of how to use a course filter to fetch a specific course.

    $filter = new Pulsestorm\Blackboard\Soap\Parameters\Course\CourseFilter;
    $filter->filterType = '1'; //per CourseFitler.html -- a filter type of `1` filters by course id

    $filter->courseIds  = '2015-4040-915';    
    $course = $client_course->getCourse($session_id, $filter);        
    var_dump($course);

If you've got more examples we'd [love to see them](https://github.com/astorm/blackboard-soap-client/issues/11).