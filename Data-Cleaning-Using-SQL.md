## Project goal
In this portfolio project, I use SQL to **clean** the Nashville Housing Data dataset that contains home value data in Nashville, the capital city of the U.S. state of Tennessee.

#### About data cleaning
**Data cleaning**, also known as **data cleansing**, is a critical step in the data preparation process. It involves identifying and correcting errors, inconsistencies, and inaccuracies in the data to ensure that it is accurate, reliable, and ready for analysis. 

Data cleaning typically involves the following tasks:
* _Handling Missing Values_: Identifying and dealing with missing data points.
* _Removing Duplicates_: Identifying and removing duplicate records or entries from the dataset to avoid redundant information.
* _Standardizing Data_: Ensuring consistent data formats, units, and representations across the dataset.
* _Data Transformation_: Modifying original data to bring it into a suitable format for analysis, visualization, or other data processing tasks.
* _Dealing with Inconsistencies_: Resolving inconsistencies in the data, such as contradictory information or conflicting data entries.

## Cleaning Data

#### Standardizing Data. Correcting data formats.
The `SaleDate` field was automatically imported as of the `DATETIME` data type, which resulted in empty values in the time part for all records.

Example: `"2013-04-09 00:00:00.000"`.
So, I change the data type to DATE:

``` sql
ALTER TABLE [dbo].[NashvilleHousing]
ALTER COLUMN SaleDate DATE;
```
That's it. Now the field entry looks as needed, `"2013-04-09"`

#### Handling Missing Values
First check if table has columns with missing (`NULL`) values. 
The check revealed that there are 29 rows with `NULL` value in the `PropertyAddress` column.

``` sql
SELECT * FROM [dbo].[NashvilleHousing] WHERE [PropertyAddress] IS NULL
```
It's important to investigate if there is a way to somehow fill in missing data instead of just deleting it.
After a thorough investigation of the dataset, it became clear that the `ParcelID` field has no `NULL` values. Moreover, it is connected with the PropertyAddress field 1-to-1, which means that rows with the same `ParcelID` have the same `PropertyAddress`.

Let's check if it's possible to populate `PropertyAddress` missing data by looking up records with the same `ParcelID`:

``` sql
SELECT 
    nh1.[PropertyAddress], nh1.ParcelID, nh2.ParcelID, nh2.PropertyAddress
FROM 
    [dbo].[NashvilleHousing] nh1
JOIN [dbo].[NashvilleHousing] nh2 ON nh1.ParcelID = nh2.ParcelID 
WHERE 
    nh1.PropertyAddress IS NULL AND nh2.PropertyAddress IS NOT NULL
```
<img width="408" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/8c1eb116-f035-40d7-9b18-854308cc0ade">

Yes, it's possible. So, update the missing `PropertyAddress` values:

``` sql
UPDATE nh1
SET nh1.[PropertyAddress] = ISNULL(nh1.[PropertyAddress], nh2.[PropertyAddress])
FROM 
    [dbo].[NashvilleHousing] nh1
JOIN [dbo].[NashvilleHousing] nh2 ON nh1.ParcelID = nh2.ParcelID 
WHERE nh1.PropertyAddress IS NULL AND nh2.PropertyAddress IS NOT NULL
```
That worked. Now, there are now `NULL` values in the `PropertyAddress` column.


#### Data Transformation. Breaking out Address fields into separate columns.

The `OwnerAddress` column has values like `"8132  BONNAFAIR DR, HERMITAGE, TN"` that include Address, City and State.
Let's break it out into individual columns with address, city, and state.

Extracting necessary parts from the address:
``` sql
SELECT 
    OwnerAddress AS full_address,
    PARSENAME(REPLACE(OwnerAddress, ',', '.'), 3) AS Address,
    PARSENAME(REPLACE(OwnerAddress, ',', '.'), 2) AS City,
    PARSENAME(REPLACE(OwnerAddress, ',', '.'), 1) AS State
FROM [dbo].[NashvilleHousing];
```
Creating new columns: `OwnerSplitAddress`, `OwnerSplitCity`, and `OwnerSplitState`:

``` sql
ALTER TABLE [dbo].[NashvilleHousing]
ADD OwnerSplitAddress NVARCHAR(255);

ALTER TABLE [dbo].[NashvilleHousing]
ADD OwnerSplitCity NVARCHAR(255);

ALTER TABLE [dbo].[NashvilleHousing]
ADD OwnerSplitState NVARCHAR(255);
```

Filling in new columns `OwnerSplitAddress`, `OwnerSplitCity`, and `OwnerSplitState`:
``` sql
UPDATE [dbo].[NashvilleHousing]
SET OwnerSplitAddress = PARSENAME(REPLACE(OwnerAddress, ',', '.'), 3);

UPDATE [dbo].[NashvilleHousing]
SET OwnerSplitCity = PARSENAME(REPLACE(OwnerAddress, ',', '.'), 2);

UPDATE [dbo].[NashvilleHousing]
SET OwnerSplitState = PARSENAME(REPLACE(OwnerAddress, ',', '.'), 1);
```
This is how split fields look now:
<img width="257" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/de6d8127-7da6-434a-87e4-20e9b102b113">


There is another Address field `PropertyAddress` in the dataset that holds address and city information inside. Let's split it into two individual columns: `PropertySplitAddress` and `PropertySplitCity`:

``` sql
ALTER TABLE [dbo].[NashvilleHousing]
ADD PropertySplitAddress NVARCHAR(255);

UPDATE [dbo].[NashvilleHousing]
SET PropertySplitAddress = PARSENAME(REPLACE(PropertyAddress, ',', '.'), 2);

ALTER TABLE [dbo].[NashvilleHousing]
ADD PropertySplitCity NVARCHAR(255);

UPDATE [dbo].[NashvilleHousing]
SET PropertySplitCity = PARSENAME(REPLACE(PropertyAddress, ',', '.'), 1);
```

#### Fixing data inconsistency
Currently, the `SoldAsVacant` field contains the following distinct values: `'N'`, `'No'`, `'Y'`, `'Yes'`. It's inconsistent data, as we have different representations for the same concept (`'Yes'` and `'Y'` both representing the affirmative response).
<img width="118" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/a4ee3217-4097-4279-97f6-5a612552e738">

Let's fix it by standardizing these attributes so that we have only `'Yes'` and `'No'` values in the column:

``` sql
UPDATE dbo.NashvilleHousing
SET SoldAsVacant = 
    CASE 
        WHEN SoldAsVacant = 'Y' THEN 'Yes'
	WHEN SoldAsVacant = 'N' THEN 'No'
        ELSE SoldAsVacant
    END;
```
Now, the column values are consistent and look as follows: 
<img width="118" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/277d800e-cbe6-46b5-ae8b-e587937c313c">


#### Removing Duplicates
First, choose columns that define what makes a row a duplicate. It will be `ParcelID`, `PropertyAddress`, `SalePrice`, `SaleDate` and `LegalReference`.

Next, check if there are duplicates in the dataset based on the selected columns:

``` sql
WITH find_duplicates_cte AS (
SELECT 
    *,
    ROW_NUMBER() OVER(
	PARTITION BY
	    ParcelID
	   ,PropertyAddress
	   ,SalePrice
           ,SaleDate
          ,LegalReference
	ORDER BY
	    UniqueID 
    ) AS row_num
FROM dbo.NashvilleHousing
)
SELECT 
    *
FROM find_duplicates_cte
WHERE row_num > 1;
```
There are 104 duplicate rows.

Let's remove them:

``` sql
WITH find_duplicates_cte AS (
SELECT 
    *,
    ROW_NUMBER() OVER(
	PARTITION BY
	    ParcelID
	   ,PropertyAddress
	   ,SalePrice
           ,SaleDate
          ,LegalReference
	ORDER BY
	    UniqueID 
    ) AS row_num
FROM dbo.NashvilleHousing
)

DELETE FROM find_duplicates_cte
WHERE row_num > 1;
```
Now all duplicates are removed.


#### Deleting unused columns
Since I broke out the address fields, `PropertyAddress` and `OwnerAddress`, into separate columns, there is no need for them anymore.
Besides, it seems that the `TaxDistrict` field won't be useful too.
So, let's delete these three columns:

``` sql
ALTER TABLE dbo.NashvilleHousing
DROP COLUMN PropertyAddress, OwnerAddress, TaxDistrict
```
