# REVIEW WALKTHROUGH
###(Incomplete)

First, fill in FISConstants: 
   * use the previous labs client id / secret 
   * show them how to make a new auth token (github settings > personal access tokens > generate new token). Show them the different permissions they can set, tell them to think about what they need their app to do. 
   * in .h: `extern NSString *const GITHUB_CLIENT_ID;` 
   * in .m: `NSString *const GITHUB_CLIENT_ID = @"stuff goes here";`

1. Touch on why we need the auth token. Once that's established, click the link in the lab to go to the doc, and point out what the request URL should look like. So its just a GET, we're used to that. Write it out, then in the completion block, cast it as a `NSHTTPURLResponse` so you can check the status code — `YES` if 204, `NO` if 404.

```obj-c
+(void)checkIfRepoIsStarredWithFullName:(NSString *)fullName CompletionBlock:(void (^)(BOOL starred))completionBlock
{
    // create a session
    NSURLSession *thisSession = [NSURLSession sharedSession];
    
    // create a string to create a URL
     NSString *urlString = [NSString stringWithFormat:@"%@/user/starred/%@?client_id=%@&client_secret=%@&access_token=%@", GITHUB_API_URL, fullName, GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET, GITHUB_AUTH_TOKEN];
    NSURL *thisURL = [NSURL URLWithString:urlString];
    
    // create NSURLSessionDataTask using thisSession
    NSURLSessionDataTask *thisTask = [thisSession dataTaskWithURL:thisURL
    completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {

        // recast response as NSHTTPURLResponse
        // so we can directly check the status code (NSInteger)
        NSHTTPURLResponse *urlResponse = (NSHTTPURLResponse *)response;
        
        if (urlResponse.statusCode == 204)
        {
            completionBlock(YES);
        }
        else if (urlResponse.statusCode == 404)
        {
            completionBlock(NO);
        }
    }];
    
    [thisTask resume];
}
```

