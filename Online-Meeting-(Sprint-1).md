Online Meeting (Thursday September 14, 2017 - Friday September 22, 2017)

All online discussions are done through Slack. The following is a summary of what was discussed.

- Framework discussion
- Domain was purchased
- Invitation was sent to connect to repo
- Distribution of tasks (front end, back end)
- Meeting times
- Discussed about how to peer review, as pointed out by the TA's
- Slack uses threads
   - Different threads were made to organize discussions: Backend, Frontend, general, Meeting-times
- Team leader kevin added the new team members to slack and invited them to the github
- Tasks/goal of the project were reintroduced to the new team members
- 4 people for front end and 4 people for back end
- droplet was set on digital ocean by kevin
  - info: IP : 138.197.154.116  
          usernames: kevin, brandon, yvann, han, laurie, liyuan, neqqash, rami      
          passwords: ChuckNorris420 (for everyone)  
  - can SSH into the droplet:  USERNAME@138.197.154.116  
                               ChuckNorris420  
  - Domain is pointed to droplet
- Backend was commenced by Brandon, tutorial was made on how to setup the local environment
- Seperate repo was made for backend
- Frontend group were advised to learn javascrit and JSON and how to make API calls on JS
- Tutorial was sent on how to install laravel on MAC
- "Link" on the website was suggested to be substituted by "Sign in" and "Sign up" or a "Sign up" in which an "Already a member" is linked to a page for "Sign in" and vice versa
- Branch was created for frontend + backend
   - The following was advised for the front end team:  
      -so any html files should now be under /resources/views directory  
      -html files should now have the extension .blade.php instead of .html  
      -any assets such as css, js files, fonts, images are under the /public folder  
      -to create new routes e.g classifiedz.xyz/about, you'd have to add a new route in /routes/web.php with '/about' as 
       the first parameter. return statement should be  'return view('anyAppropriateName');'.You would then need to create 
       anyAppropriateName.blade.php which will contain all the html stuff 