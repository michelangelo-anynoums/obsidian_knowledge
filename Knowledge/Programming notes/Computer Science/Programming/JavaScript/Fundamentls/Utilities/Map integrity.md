# 🗺️ Geographical Maps in JavaScript

> [!abstract] 🎯 What is it? A geographical map allows us to display locations, coordinates, markers and geographical information directly in a web application.

## 1. 🌍 Leaflet.js

**Leaflet** is a lightweight JavaScript library for interactive maps.

```js
<div id="map" style="height: 400px;"></div>
```

Import Leaflet:

```js
<link rel="stylesheet"
href="https://unpkg.com/leaflet/dist/leaflet.css">

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
```

## 2. 📍 Create a Map

```
const map = L.map('map').setView(
  [40.4168, -3.7038],  // Madrid
  6                   // Zoom
);
```

- `setView()` → Sets the map position.
- Latitude → North / South.
- Longitude → East / West.
- Zoom → Controls map magnification.

## 3. 🧩 Add Map Tiles

Map tiles provide the geographical background.

```js
L.tileLayer(
  'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
  {
    attribution: '&copy; OpenStreetMap'
  }
).addTo(map);
```

## 4. 📌 Add a Marker

Display a location on the map.

```js
L.marker([40.4168, -3.7038])
  .addTo(map)
  .bindPopup('Madrid, Spain');
```

## 5. 🖱️ Handle Map Clicks

Get geographical coordinates when clicking the map.

```js
map.on('click', (event) => {

  const lat = event.latlng.lat;
  const lng = event.latlng.lng;

  console.log(lat, lng);

});
```

## 6. 📦 Add Multiple Markers

Use an array of locations.

```js
const cities = [
  { name: 'Madrid', lat: 40.4168, lng: -3.7038 },
  { name: 'Barcelona', lat: 41.3874, lng: 2.1686 },
  { name: 'Paris', lat: 48.8566, lng: 2.3522 }
];

cities.forEach(city => {

  L.marker([city.lat, city.lng])
    .addTo(map)
    .bindPopup(city.name);

});
```

## 7. 🎨 Draw a Circle

Represent an area around a geographical point.

```js
L.circle([40.4168, -3.7038], {
  radius: 1000,
  color: 'blue',
  fillOpacity: 0.2
}).addTo(map);
```

`radius` is measured in metres.

## 8. 🧠 Useful JavaScript Concepts

|Method|Purpose|
|---|---|
|`L.map()`|Create a map|
|`setView()`|Set map position|
|`L.marker()`|Add a marker|
|`bindPopup()`|Add information popup|
|`L.circle()`|Draw a circle|
|`map.on()`|Listen for map events|
|`addTo()`|Add an element to the map|

---

## 💡 Remember

- **Leaflet** → Interactive maps.
- **Latitude + Longitude** → Geographical position.
- **Markers** → Specific locations.
- **Popups** → Information about locations.
- **Zoom** → Map magnification.
- **Events** → Interaction with the map.

> [!tip] 🚀 Key idea JavaScript + Leaflet = Interactive geographical maps with very little code.

**Official library:** [https://leafletjs.com/](https://leafletjs.com/)

