# India Tourism JSON Dataset

This repository contains structured data of the **top tourist destinations in India** across various states. The data is provided in two JSON formats for convenience, making it easy to use for applications, websites, or data analysis purposes.

---

## JSON File Structure

### 1. Flat Records Format ('option1')
- **File Name Example:** 'MP1.json'
- **Structure:**
  Each tourist place is represented as a separate object with the following fields:
  ```json
  {
    "state": "State Name",
    "city": "City Name",
    "tourist_place": "Place Name"
  }
   example entry - option 1
{
  "state": "Maharashtra",
  "city": "Mumbai",
  "tourist_place": "Gateway of India"
}
 ## Ideal for applications where each tourist place is treated as an individual entry, such as search or filter operations.

### 2. Grouped Format ('option2')

- **File Name Example:** 'MP2.json'

- **Structure:**
Tourist places are grouped by state and city. Each state contains a list of cities, and each city contains a list of its top tourist places.
{
  "state": "State Name",
  "cities": [
    {
      "city": "City Name",
      "top_places": ["Place 1", "Place 2", "Place 3", ...]
    }
  ]
}
  example entry - option 2
  {
  "state": "Maharashtra",
  "cities": [
    {
      "city": "Mumbai",
      "top_places": ["Gateway of India", "Marine Drive", "Elephanta Caves"]
    }
  ]
}
 ### Suitable for displaying hierarchical data, like state → city → tourist places in web or mobile applications.

### States Covered

The dataset includes the top tourist states in India, with multiple top cities and their main attractions, including:

# Uttar Pradesh

# Tamil Nadu

# Andhra Pradesh

# Karnataka

# Gujarat

# Rajasthan

# Maharashtra

# Kerala

# West Bengal

# Punjab

# Uttarakhand

# Madhya Pradesh

# Odisha

# Assam

Each state JSON file follows the same structure for both option1 and option2 formats.

How to Use

Option 1: Iterate over each object to display or filter tourist places individually.

Option 2: Iterate over states and cities to display a hierarchical view (state → city → places).

Ideal for building travel guides, apps, or interactive maps.

### Example Usage in JavaScript
// Load JSON
const tourismData = require('./maharashtra_grouped.json');

// Print all cities in Maharashtra
tourismData.cities.forEach(cityObj => {
  console.log(`City: ${cityObj.city}`);
  console.log(`Top Places: ${cityObj.top_places.join(', ')}`);
});
This dataset provides a ready-to-use structure for developers, data analysts, or travel enthusiasts who want organized information about India's most visited tourist places.



### created by Shreshtha Gupta <guptashreshtha011>


