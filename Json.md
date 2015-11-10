    {
        "response": {
            "count": 100,
            "count_non_duplicate": 65,
            "errorCode": 0,
            "generated_at": 1323697008,
            "message": "Success",
            "status": "SUCCESS","
            "tweets": [
                {
                    "createdAtTimestamp": 1323822326,
                    "dupeOf": "",
                    "fromUser": "JohnDoe",
                     "fromUserIdStr": "131859120683892737",
                     "idStr": "131859082729635840",
                     "is_duplicate": false,
                     "profileImageUrl": "http://a0.twimg.com/profile_images/1442909764/photo_nil_parra_normal.jpg",
                     "text": "VMware to Present at UBS Global and Technology Services Conference\\nhttp://t.co/Dd5Tqzcx"
                },
                {
                    "createdAtTimestamp": 1323713368,
                    "dupeOf": "",
                    "fromUser": "jackMac",
                    "fromUserIdStr": "131859120683892737",
                    "idStr": "131859082729635840",
                    "is_duplicate": false,
                    "profileImageUrl": "http://a0.twimg.com/profile_images/1442909764/photo_nil_parra_normal.jpg",
                    "text": "VMware 2 to Present at UBS Global 2 and Technology Services 2 Conference\\nhttp://t.co/Dd5Tqzcx"
                }
            ]
        }
    }
    

        NSString* respString = @"{"
            @"\"response\": {"
                @"\"count\": 100,"
                @"\"count_non_duplicate\": 65,"
                @"\"errorCode\": 0,"
                @"\"generated_at\": 1323697008,"
                @"\"message\": \"Success\","
                @"\"status\": \"SUCCESS\","
                @"\"tweets\": ["
                           @"{"
                               @"\"createdAtTimestamp\": 1323822326,"
                               @"\"dupeOf\": \"\","
                               @"\"fromUser\": \"JohnDoe\","
                               @"\"fromUserIdStr\": \"131859120683892737\","
                               @"\"idStr\": \"131859082729635840\","
                               @"\"is_duplicate\": false,"
                               @"\"profileImageUrl\": \"http://a0.twimg.com/profile_images/1442909764/photo_nil_parra_normal.jpg\","
                               @"\"text\": \"VMware to Present at UBS Global and Technology Services Conference\\nhttp://t.co/Dd5Tqzcx\""
                           @"},"
                           @"{"
                               @"\"createdAtTimestamp\": 1323713368,"
                               @"\"dupeOf\": \"\","
                               @"\"fromUser\": \"jackMac\","
                               @"\"fromUserIdStr\": \"131859120683892737\","
                               @"\"idStr\": \"131859082729635840\","
                               @"\"is_duplicate\": false,"
                               @"\"profileImageUrl\": \"http://a0.twimg.com/profile_images/1442909764/photo_nil_parra_normal.jpg\","
                               @"\"text\": \"VMware 2 to Present at UBS Global 2 and Technology Services 2 Conference\\nhttp://t.co/Dd5Tqzcx\""
                           @"}"
                        @"]"
            @"}"
        @"}";
        
        SBJsonParser* json = [[[SBJsonParser alloc] init] autorelease];
        NSError* error = nil;
        NSDictionary* respDict = [json objectWithString:respString error:&error];

