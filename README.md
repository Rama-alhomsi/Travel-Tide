# Travel Tide

Travel Tide is a data-driven project that analyzes user behavior on a travel booking platform. It focuses on sessions, flight bookings, hotel stays, and browsing patterns to gain actionable insights.

## 1. Objective

The primary goal of this SQL script is to identify and classify user behavior based on travel-related metrics, including flight booking patterns, hotel preferences, browsing behavior, and the use of discounts and perks. Users are grouped and scaled using these metrics to build indices and then classified into groups such as "Luxury Traveler", "Frequent Traveler", and "Family Traveler". The final output combines user demographic data with these behavioral insights.

## 2. Key Steps Involved

### Filtering Sessions for 2023 (sessions_2023)
The data is restricted to sessions that started on or after January 4, 2023, to focus on recent user activity.

### Filtering Frequent Users (filtered_users)
Users with more than 7 sessions during this period are selected for further analysis.

### Flight Metrics Calculation (flight_metrics)
- **Discounted Flight Proportion:** The share of flights booked with a discount.
- **Average Flight Discount:** The average discount amount per flight.
- **ADS (Average Dollars Saved) per km:** Calculated from the flight discount amount and the distance traveled, using the Haversine distance formula.
- **Average Checked Bags:** The average number of checked bags.
- **Total Free Checked Bags:** The number of flights with at least one checked bag.
- **Total Distance Traveled:** Total kilometers flown by the user.
- **Total Discounted Trips:** The number of trips where a flight discount was applied.
- **Total Flights Booked:** The total number of flights booked by the user.
- **Average Seats Booked:** The average number of seats booked per flight, useful for identifying family travelers.

### Browsing Metrics Calculation (browsing_metrics)
- **Average Session Time:** The average duration of a user session.
- **Total Page Clicks:** The total number of clicks made by the user.
- **Conversion Rate:** The percentage of sessions that resulted in a flight booking.

### Hotel Metrics Calculation (hotel_metrics)
- **Total Hotel Spending:** Total expenditure on hotels.
- **Average Cost per Night:** The average cost per hotel room per night.
- **Average Rooms Booked:** The average number of hotel rooms booked per stay.
- **Total Nights:** The total number of nights stayed in hotels.

### Perks Summary (perks_summary)
- **Cancellation Preference:** Counts how often a user cancels bookings.
- **Flight Discount Lover and Hotel Discount Lover:** Flags users who book discounted flights or hotels in more than half of their sessions.
- **Frequent Traveler:** Flags users based on their average distance traveled per discounted trip.
- **Family Traveler:** Flags users who consistently book more than one seat.

### Combining Metrics (combined_metrics)
Merges flight, hotel, and browsing metrics into a single dataset, so that all relevant features are represented even if a user did not take part in one activity (for example, booked hotels but not flights).

### Scaling the Metrics (scaled_metrics)
All metrics are min-max scaled to a range of 0 to 1, so that different metrics are comparable and can contribute equally to the indices.
Key scaled metrics include the discounted flight proportion, average flight discount, ADS per km, average checked bags, session time, page clicks, and conversion rate.

### Final Indices and Classification (final_metrics and combined_final)
- **Bargain Hunter Index:** Combines scaled metrics that reflect the user's tendency to hunt for discounts.
- **Flight Index:** An overall score based on flight-related behavior.
- **Browsing Index:** Measures engagement based on session time, clicks, and conversions.
- **Hotel Index:** Measures hotel-related behavior, such as average cost per night and rooms booked.
- **User Group Classification:** Categorizes users into five groups based on their behavior: Comfort Seeker, Frequent Traveler, Exclusive Discount Lover, Family Traveler, and Luxury Traveler.
- **Preferred Perk:** Determines the user's most preferred perk, such as free cancellation, exclusive flight or hotel discounts, or free checked bags.

### Final Output
The final output (`Travel_Tide.csv`, 5,998 users) merges the behavioral insights with user demographic data such as birthdate, gender, marital status, and home location. This gives a complete view of each user, both demographically and behaviorally.

## 3. Assumptions

- **Session Data:** Only users with more than 7 sessions are considered "frequent users", as they are assumed to be more engaged.
- **Flight and Hotel Discount Behavior:** Users who repeatedly book flights or hotels with discounts are classified as "Discount Lovers".
- **Family Travelers:** Users who consistently book more than one seat are assumed to be traveling with family or in groups.
- **Free Cancellation:** Users who cancel bookings are assumed to prefer free cancellation options.
- **Frequent Travelers:** Users who travel long distances per discounted trip on average are flagged as frequent travelers.

## 4. Observations

- **Comprehensive Metrics:** The script calculates an extensive set of metrics for flights, hotels, and browsing, allowing for deep behavioral insights.
- **User Group Classification:** The classification provides a user profile that can be used for personalized marketing or tailored perks.
- **Comparability:** By normalizing the metrics, the model makes different types of behavior directly comparable.

## 5. Recommendations

- **Personalized Offers:** Use the classification to target users with personalized travel offers or loyalty perks based on their behavior (for example, offering exclusive discounts to "Exclusive Discount Lovers").
- **Improved User Engagement:** Use browsing behavior (clicks, session time) to deliver targeted content and improve the conversion rate, especially for users who browse a lot but rarely book.
- **Family Travel Packages:** Offer family travel packages to users identified as family travelers based on their seat booking patterns.

## 6. Conclusion

This SQL script provides a detailed, data-driven approach to understanding user behavior in a travel context. By combining metrics across several dimensions (flights, hotels, and browsing), the model classifies users into distinct groups and identifies behavioral patterns that can be used for marketing, retention, and personalized user experiences.

## Resources

- [Presentation Slides](https://www.canva.com/design/DAGQAMlsxF8/fxk64LCzDlq4Fh5RV8yg1Q/edit?utm_content=DAGQAMlsxF8&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [Dashboard in Tableau]([https://public.tableau.com/views/BehaviorIndicesClustering/TravilTide?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link](https://public.tableau.com/views/TravelTideCustomerSegmentation_17961547555500/CustomerSegmentation))
- [Video Presentation](https://www.canva.com/design/DAGQAMlsxF8/Nj_mHGCxZKtL4H4MCbmsJg/view?utm_content=DAGQAMlsxF8&utm_campaign=designshare&utm_medium=link&utm_source=recording_view&continue_in_browser=true)
