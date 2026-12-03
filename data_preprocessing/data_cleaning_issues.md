### olist_geolocation_dataset issues
initial rows = 1,000,163
exact duplicates = 261,831 (fix: keep the first one drop the rest duplicate)
duplicates by 'geolocation_zip_code_prefix','geolocation_city','geolocation_state' = 710,420 (latitudes and longitudes are slightly change)(fix: keep the median latitude and longitude for each zip_code_prefix, city and state combination)

After fixing above two issues remaining rows = 27,912

geolocation_city column has 8,583 cities having normalization and standardization issues (accent, apostrophe, hyphen)
after applying normalization only 150 cities have standardization issues

after fixing normalization issues remaining rows = 19,614

after fixing standardization issues (removing '-' invalid chars (*,... etc.))
remaining rows = 19,555


### cleaning pipeline geolocation_dataset
1. drop exact duplicates
2. apply normalization
3. apply standardization
4. group by zip_code_prefix, city and state and keep the median latitude and longitude