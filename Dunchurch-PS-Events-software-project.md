Welcome to the swanaws.github.io wiki!
Judging photographic images

000 - the Just giving page should be polled and any new gifts should be added to the table of entrants. Data required email address, screen name, donation amount, number of eligible submissions (divide donation by the minimum expected for the event and round answer to the nearest while integer), images submitted, event number, event name, image received date, competition close date,

002 - event information required: event number (auto generated based on yymmdd-999 with leading zeroes), event name (must be unique), event rules, event maximum width, event maximum height / depth, event maximum submissions (default 1), event entrance fee per image (money 2 decimal places), event prizes (colon separated parsible list "prize name"/"prize value":etc.), event donation page URL, external judges email addresses ( list separated by semicolon)

004 - image information: image number(auto generated 6 digits with leading zeroes), owner email address, event number, original submitted size (h x w in pixels), event resized to (h x w in pixels or none if no change), event selection scores (number of times given a 1:count/2:count/3:count/4:count/5:count),event best image choice (count times selected as favourite image), event selected for external judging, event external placing, external best image placing

010 - email sent to people who make a donation, greater than a parameter value giving them a URL that will allow them to upload a photo.

012 - if there are already images stored for that email address the donation amount should be checked (divide donation by the minimum expected for the event and round answer to the nearest while integer) if they new image when added would not exceed the number of the donation check. It can be added as a new image. If it would exceed the number of the donation check then the existing images should be presented as thumbnails and the submitter asked to select the one they wish to replace, the new image should be substituted for the existing one after the sizing checks are carried out.

020 - the meta data of the uploaded photo should be checked for size for maximum dimensions.  Parameters to hold the event size maximum width and maximum height.

030 - the uploaded image meta data should be checked and a determination made as to whether the width or height is the longest. 

040 - the longest side should be compared to the event maximum for the same i.e. image width to event max width or image height to maximum event height. 
       If the image size is greater than it should be resized using a resize similar to fast tone resize and the resulting image displayed back to the submitter asking if they are happy with the resulting image or if they wish to cancel and re-submit after re-sizing the image themselves to fall within the events expected size.
        if the image size is smaller then, the submitter should be asked if they wish it to be re-sized based on the longest edge to the expected event size if they say yes it should be re-sized based on the longest edge. If they say no and both image dimensions are within the event maximum, then it should be saved as it stands.

050 - the final image should be stored in a AWS S3 bucket
060 – the main present page will be a landscape formatted html page with dimensions of 1920 x 1080 with the image display area centred width and biased towards the top of the screen to leave space for the voting buttons at bottom. 

062 - the images should be available for display using albums to hold event entrants and a carousel to display them.

070 - several viewing options will be required:

	The following control needs to be applied to all images to protect the owners’ copyright.
 
If an attempt is made to take a screen shot or to download the image by right clicking or by highlighting any part of the image area with a screenshot drag box the image should have the copyright © page made visible. The copyright page should be loaded to the layer above the image with the property set to invisible at 
Loading. This applies to all options for image display.
 
Pre-event options
Visitor (no donation made) only
a.	only allowed after the external judging of the event and can only view the images, with entries earning an award in ascending order at the end of the carousel. The carousel page change will be timed at 20 seconds (can be overridden using manual forward and back).
Participants (donation made)
b.	View entries (available after entry close date until 1 day before event)
c.	Member scoring (five scoring buttons, selected by clicking button or keying a number from 1 to 5 (defaults to 1 for each new image displayed) and favourite image button, each image on screen for 15 seconds or until a score registered, with a countdown counter which turns red and starts to beep at 5 seconds to go   (beep to have volume control and mute option), a maximum of 5 images can be selected during run through, after voting for all images has been carried out. the user must choose their favourite image form those they have selected images displayed on a user controlled carousel when choice made carrousel exits and member scoring no longer available for that user
d.	Member viewing (available after member has scored the images for the event until the day before the event) images presented in a random order with the users score shown by colouring the button blue. After the event shown as per visitor option but the counts for each score shown under the score.

Judges viewing 
e.	Preview option untimed carousel moving forward and back in the order that will be used for the competition. Judge will be allowed to add memory jog notes only displayed for the email address of the judge who logged them. Photographer names not shown, Titles shown,
f.	Event judging preview round – all images selected for Judging shown in order with title only and a 10 second change (configurable) option to run a second preview round should be available.
g.	Judges comments round on the competition screen there should be an option to “Hold Back” any image as per favourite image the carousel should loop back to the beginning until all images left have been scored.
Scoring options marks out of 20 (configurable to any top number) or by giving an award – Commended, Highly commended, 3rd place, 2nd place and 1st place
h.	Summary carousel to display award winning images in reverse order finishing with the winning image 10 second delay between image then 20 second delay after the winning image before restarting the loop, the loop and be stopped at anytime.

Notes for future 
1.	Ability to add voice commentary to an image. 



General Notes
1.	Anticipate using AWS services as much as possible S3 buckets, dynamo DB, AWS carousel etc.
2.	Donor details capture screen
3.	Image details edit screen
4.	Event setup screen
5.	Image removal screen
6.	Image acceptance screen
7.	Email template screen 
8.	Auto reply to new donators being added to the list of donors 
9.	Roles – donor, judge, committee member, web master, administrator
