- @todo [Issue #9](https://github.com/astorm/blackboard-soap-client/issues/9)
- @todo [Issue #10](https://github.com/astorm/blackboard-soap-client/issues/10)

Registering a Proxy tool is sort of like getting an API key for an oAuth application.  It's something you'll need to do before you can make an API call.

To register a tool using the blackboard-soap-client library, use the following code

    //the blackboard URL of your system
    $blackboard_url         = 'https://example.blackboard.com';
    
    //A unique string to identify your company    
    $client_vendor_id       = 'YourCompanyName';
    
    //A unique string to indentify the specific program using the api
    $client_program_id      = 'MyEnrollmentValidationScript';

    //the registration password ensures the entire 
    //world can't randomly create tools. Find/Set it at
    //System Admin -> Building Blocks -> Proxy Tools -> Manage Global Properties    
    $registration_password  = 'globaltools';
    
    //A description of your program -- displayed to blackboard adminsitrator
    $description            = 'A program to validate enrollments from the SIS';
    
    //A proposed initial password/shared-secret you'll use to access the API
    //via this proxy tool.  Can be changed by blackboard administrator
    $initial_shared_secret  = 'aninitialpasswordforthetool';
    
    //a list of the methods you want your API to have access to
    //@todo -- is this the full list of methods? Issue #9
    $methods                = [
				"Context.WS:login", 
				"Context.WS:loginTool", 
				"Context.WS:emulateUser", 
				"Context.WS:extendSessionLife", 
				"Context.WS:getMemberships", 
				"Context.WS:getMyMemberships",
				"Context.WS:initialize",
				"Course.WS:changeCourseBatchUid",
				"Course.WS:changeCourseCategoryBatchUid",
				"Course.WS:changeCourseDataSourceId",
				"Course.WS:changeOrgBatchUid",
				"Course.WS:changeOrgCategoryBatchUid",
				"Course.WS:changeOrgDataSourceId",
				"Course.WS:createCourse",
				"Course.WS:createOrg",
				"Course.WS:getAvailableGroupTools",
				"Course.WS:getCartridge",
				"Course.WS:getCategories",
				"Course.WS:getClassifications",
				"Course.WS:getCourse",
				"Course.WS:getCourseCategoryMembership",
				"Course.WS:getGroup",
				"Course.WS:getOrg",
				"Course.WS:getOrgCategoryMembership",
				"Course.WS:getServerVersion",
				"Course.WS:getStaffInfo",
				"Course.WS:initializeCourse",
				"Course.WS:saveCartridge",
				"Course.WS:saveCourse",
				"Course.WS:saveCourseCategory",
				"Course.WS:saveGroup",
				"Course.WS:saveOrgCategory",
				"Course.WS:saveOrgCategoryMembership",
				"Course.WS:saveStaffInfo",
				"Course.WS:setCourseBannerImage",
				"Course.WS:updateCourse",
				"Course.WS:updateOrg",
				"Announcement.WS:getCourseAnnouncements",
				"Announcement.WS:getOrgAnnouncements",
				"Announcement.WS:getSystemAnnouncements",
				"Announcement.WS:initializeAnnouncementWS",
				"Announcement.WS:createCourseAnnouncements",
				"Announcement.WS:createOrgAnnouncements",
				"Announcement.WS:createSystemAnnouncements",
				"Announcement.WS:updateCourseAnnouncements",
				"Announcement.WS:updateOrgAnnouncements",
				"Announcement.WS:updateSystemAnnouncements",
				"Announcement.WS:getServerVersion",
				"Gradebook.WS:getAttempts",
				"Gradebook.WS:getGradebookColumns",
				"Gradebook.WS:getGradebookTypes",
				"Gradebook.WS:getGrades",
				"Gradebook.WS:getGradingSchemas",
				"Gradebook.WS:getRequiredEntitlements",
				"Gradebook.WS:getServerVersion",
				"Gradebook.WS:initializeGradebookWS",
				"Gradebook.WS:saveAttempts",
				"Gradebook.WS:saveColumns",
				"Gradebook.WS:saveGradebookTypes",
				"Gradebook.WS:saveGrades",
				"Gradebook.WS:saveGradingSchemas",
				"CourseMembership.WS:getCourseMembership",
				"CourseMembership.WS:getCourseRoles",
				"CourseMembership.WS:getGroupMembership",
				"CourseMembership.WS:getServerVersion",
				"CourseMembership.WS:initializeCourseMembershipWS",
				"Content.WS:addContentFile",
				"Content.WS:updateContentFileLinkName",
				"Content.WS:getContentFiles",
				"Content.WS:getFilteredContent",
				"Content.WS:getReviewStatusByCourseId",
				"Content.WS:getFilteredCourseStatus",
				"Content.WS:getLinksByReferrerType",
				"Content.WS:getLinksByReferredToType",
				"Content.WS:getTOCsByCourseId",
				"Content.WS:initializeContentWS",
				"Content.WS:initializeVersion2ContentWS",
				"Content.WS:getRequiredEntitlements",
				"Content.WS:saveContent",
				"Content.WS:saveCourseTOC",
				"Content.WS:saveContentsReviewed",
				"NotificationDistributorOperations.WS:getServerVersion",
				"NotificationDistributorOperations.WS:initializeNotificationDistributorOperationsWS",
				"NotificationDistributorOperations.WS:setDistributorAvailabilityForUser",
				"NotificationDistributorOperations.WS:registerDistributorResults",
				"NotificationDistributorOperations.WS:",
				"User.WS:getServerVersion",
				"User.WS:initializeUserWS",
				"User.WS:saveUser",
				"User.WS:saveObserverAssociation",
				"User.WS:saveAddressBookEntry",
				"User.WS:getUser",
				"User.WS:getAddressBookEntry",
				"User.WS:getObservee",
				"User.WS:changeUserBatchUid",
				"User.WS:changeUserDataSourceId",
				"User.WS:getSystemRoles",
				"User.WS:getInstitutionRoles",
				"User.WS:getUserInstitutionRoles",
				"Calendar.WS:initializeCalendarWS",
				"Calendar.WS:createPersonalCalendarItem",
				"Calendar.WS:createCourseCalendarItem",
				"Calendar.WS:createInstitutionCalendarItem",
				"Calendar.WS:updatePersonalCalendarItem",
				"Calendar.WS:updateCourseCalendarItem",
				"Calendar.WS:updateInstitutionCalendarItem",
				"Calendar.WS:savePersonalCalendarItem",
				"Calendar.WS:saveCourseCalendarItem",
				"Calendar.WS:saveInstitutionCalendarItem",
				"Calendar.WS:getCalendarItem",
				"Calendar.WS:canUpdatePersonalCalendarItem",
				"Calendar.WS:canUpdateCourseCalendarItem",
				"Calendar.WS:canUpdateInstitutionCalendarItem",
				"Util.WS:initializeUtilWS",
				"Util.WS:getRequiredEntitlements",
				"Util.WS:checkEntitlement",
				"Util.WS:saveSetting",
				"Util.WS:loadSetting",
				"Util.WS:deleteSetting",
				"Util.WS:getDataSources"    
    ];

    //instantiate an API client
    $client = new \Pulsestorm\Blackboard\Soap\Client($blackboard_url);
    
    //the the client for blackboard's "context" API
    $client_context = $client->getContext();

    //call the registerTool method of the context API
    $result = $client_context->registerTool(null, 
        $client_vendor_id, 
        $client_program_id, 
        $registration_password, 
        $description, 
        $initial_shared_secret,
        $methods);

    //result will contain a 'status=>true'
    var_dump($result);
    
Once you're registered a tool, a Blackboard administrator will need to navigate to 

    System Admin -> Building Blocks -> Proxy Tools 
    
and activate your tool.        