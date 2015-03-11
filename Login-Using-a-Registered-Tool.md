Once you've [registered a proxy tool](https://github.com/astorm/blackboard-soap-client/wiki/Register-A-Tool), you'll need to login before you can make a successful API call.  Logging in to the API is a two stage process in Blackboard -- first you need to initialize the API to generate a session_id, then you need to authenticate the session_id

    //the URL of your blackboard system
    $blackboard_url = 'https://example.blackboard.com';
    
    //the shared secret for the API.  Readable/Settable at
    //System Admin -> Building Blocks -> Proxy Tools -> Edit
    $shared_secret  = 'your-password';

    //The vendor ID for your registered tool
    $client_vendor_id       = 'YourCompanyName';
    
    //The client ID for your registered tool
    $client_program_id      = 'MyEnrollmentValidationScript';
    
    //The expected lifetime of your API request in seconds
    $expected_life_seconds  = 5000;
    
    //instantiate a client object using
    $client = new \Pulsestorm\Blackboard\Soap\Client($blackboard_url);
    
    //fetch the client for Blackboard's context API
    $client_context = $client->getContext();

    //before we can login, we need to fetch a session_id for
    //our WS-Security header.  You can fetch a session_id
    //with the initialize method of the Context API
    $session_id     = $client_context->initialize();
    
    //once you have a session ID, you can login
    $result = $client_context->loginTool($session_id, $shared_secret, 
        $client_vendor_id, $client_program_id, null, $expected_life_seconds);
    
    var_dump($result);

Once you run the above code, you'll have an authenticated session_id, which you can use to [call a method](https://github.com/astorm/blackboard-soap-client/wiki/Call-a-Method-After-Logging-In). 