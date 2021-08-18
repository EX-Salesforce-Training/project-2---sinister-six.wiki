Jacob: 
  * Update campaign page so table refreshes when a campaign is added.
  * Update CSS on dealership page to match the lightning site.
  * Change name of Shop App. Shop mechanic???
  * Ensure customers only see customer related pages on site ie no opportunities or list of campaigns.
    - Create a chatter free user???
    - Separate CMPs in header???
    - Create init function in header that calls Apex to check if user has access to certain fields
      and return true/false and render Employee only cmps accordingly.
    - Add create user to login page. Make site accessible without login and require user to login when 
      they want to submit a job app. 

Carlo: 
  * Redo Homepage 
    * Leverage new styling to make it feel more Tesla-like
    * Fundamental restructure -- make it more modern
    * Remove "Create Opportunity" component, place it elsewhere. Possibly make it its own thing?
 * Polish Product Catalogue
    * Add padding between components
    * Leverage new styling, emphasize images more
    * Seriously. Change up that styling.

Blake:
 * change that candidate field on the job app form to only the current candidate
 * change layout of career page
   * based on current user?
 * styling
 * clean up the data tables styling
   * adjust sort
   * change info placement in the table
 * Do more tests for security