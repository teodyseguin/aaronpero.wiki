1. Login to the site.
2. Create a page content. Go to Content > Add content > Basic page.
3. The Basic page add form should open on your screen.
4. Fill in the title.
5. From the Components section, click the drop down and choose Add Jumbotron.
  * i. Add Pretitle.
  * ii. Add Main title.
  * iii. Add Contents.
  * iv. Upload a Background image.
  * vi. Add buttons.
6. From the Components section, click the drop down and choose Add Quote and Image.
  * i. Add your Quote text.
  * ii. Upload an Image.
7. From the Components section, click the drop down and choose Add Views reference.
  * i. From the Views field (it's an auto complete field), search for Listings Block (listings_block).
  * ii. Make sure the Display id being selected is Available listings.
8. From the Components section, click the drop down and choose Add Banner.
  * i. Add a Pretitle.
  * ii. Add a Main title.
  * iii. Add Contents.
  * iv. Upload a Background image.
  * v. Add a button.
9. From the Components section, click the drop down and choose Add Views reference.
  * i. From the Views field (it's an auto complete field), search for Listings Block (listings_block).
  * ii. Make sure the Display id being selected is Sold listings.
10. From the Components section, click the drop down and choose Add 2 column - Image left - Text right.
  * i. Upload an Image.
  * ii. Add a Pretitle.
  * iii. Add a Main title.
  * iv. Add Contents.
  * v. From the What we can give you (these are auto complete fields), search for existing What we can give you tags. What we can give you is a Taxonomy term, and you can add additional Taxonomy term, if you want by going to Structure > Taxonomy > What we can give you.
11. From the Components section, click the drop down and choose Add Views reference.
  * i. From the Views field (it's an auto complete field), search for Testimonials (testimonials).
  * ii. Make sure the Display id being selected is Testimonial block.
12. From the Hide title section, make sure True is selected (We don't necessarily need to display the Title from step 1)
13. Select the Published checkbox.
14. Finally click the Save button.

Additionally, keep note of the newly created Node id, of this newly created page. Then go to Configuration > System > Basic site settings and from the Front page section, Default front page field, enter /node/<node id>. Click the Save configuration button.