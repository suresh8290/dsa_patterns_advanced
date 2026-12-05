# Unit 2 – Optical and Microwave Remote Sensing: Satellites and Sensors

> **Subject:** Remote Sensing and GIS  
> **Course:** B.Tech CSE & IT – 7th Semester  
> **Unit:** 2  
> **Topics:** Optical Remote Sensing, Microwave Remote Sensing, SAR, Satellite Orbits, Sensors, Spatial Resolution, Radar Geometry, Backscattering and Speckle.

---

## Q1. Differentiate between optical and microwave remote sensing, and explain the classification of satellites based on orbit.

### 1. Optical Remote Sensing

**Optical remote sensing is a technique that uses visible, near-infrared and shortwave-infrared electromagnetic radiation to observe and identify objects on Earth's surface.**

It mainly detects sunlight reflected by objects, although some optical sensors also measure emitted thermal radiation.

Examples:
- Landsat.
- Sentinel-2.
- SPOT.
- IRS.

**Applications:**
- Vegetation monitoring.
- Land-use mapping.
- Water-body identification.
- Agricultural assessment.
- Urban planning.

### 2. Microwave Remote Sensing

**Microwave remote sensing uses microwave wavelengths to collect information about Earth's surface.**

It may use active systems such as RADAR, which transmit microwave energy and record the returned signal, or passive microwave radiometers, which detect naturally emitted microwave energy.

Examples:
- Sentinel-1 SAR.
- RADARSAT.
- ALOS PALSAR.

**Applications:**
- Flood mapping.
- Soil-moisture estimation.
- Forest monitoring.
- Surface deformation studies.
- Ice and snow monitoring.

### 3. Difference Between Optical and Microwave Remote Sensing

| Optical Remote Sensing | Microwave Remote Sensing |
|---|---|
| Uses visible, infrared and related optical wavelengths | Uses microwave wavelengths |
| Often measures reflected sunlight | Can transmit its own energy or detect natural microwave emission |
| Optical reflected-sunlight systems generally require daylight | Active microwave systems can operate day and night |
| Optical imagery is strongly affected by cloud cover | Many microwave systems can collect useful data through clouds |
| Sensitive to colour and spectral properties | Sensitive to surface roughness, moisture and dielectric properties |
| Useful for vegetation and land-cover classification | Useful for flood, soil-moisture and surface-structure studies |
| Examples: Landsat, Sentinel-2 | Examples: Sentinel-1 SAR, ALOS PALSAR |

### 4. Classification of Satellites Based on Orbit

A satellite orbit is the path followed by a satellite around Earth.

**A. Low Earth Orbit (LEO)**

- Usually located at altitudes of approximately 160–2,000 km.
- Satellites move relatively quickly around Earth.
- Commonly used for Earth observation and scientific missions.

Examples:
- Landsat.
- Sentinel-2.
- Many Earth-observation satellites.

**Applications:** Land mapping, environmental monitoring and scientific observation.

**B. Sun-Synchronous Orbit (SSO)**

- A near-polar orbit designed to pass over a location at approximately the same local solar time on successive visits.
- Provides consistent illumination conditions for optical image comparison.
- Commonly used by Earth-observation satellites.

Examples:
- Landsat.
- Sentinel-2.
- Many IRS satellites.

**Applications:** Agriculture, forestry, land-cover mapping and change detection.

**C. Geostationary Orbit (GEO)**

- Located approximately 35,786 km above Earth's equator.
- The satellite moves in the same direction and at the same angular rate as Earth's rotation.
- It appears stationary relative to a point on Earth.

Examples:
- INSAT.
- GOES.
- Meteosat.

**Applications:** Weather forecasting, cyclone monitoring and communication.

**D. Highly Elliptical Orbit (HEO)**

- Has an elliptical rather than circular path.
- The satellite's altitude varies during its orbit.
- Can provide long observation periods over selected high-latitude regions.

Example:
- Molniya orbit.

**Applications:** Communication and observation of high-latitude regions.

### 5. Visualisation of Satellite Orbits

```mermaid
flowchart TD
    A[Satellite Orbits] --> B[Low Earth Orbit]
    A --> C[Sun-Synchronous Orbit]
    A --> D[Geostationary Orbit]
    A --> E[Highly Elliptical Orbit]

    B --> F[Earth Observation]
    C --> G[Consistent Illumination]
    D --> H[Weather and Communication]
    E --> I[High-Latitude Coverage]
```

### 6. Conclusion

Optical remote sensing is useful for identifying surface features through reflected or emitted optical radiation, while microwave remote sensing is especially valuable for surface-structure and moisture studies and for observations under many cloudy conditions. Satellite orbits determine coverage, revisit behaviour and suitable applications.

**Quick Revision:**
- Optical = Visible and infrared.
- Microwave = RADAR and microwave radiometry.
- LEO = Low altitude.
- SSO = Similar local solar time.
- GEO = Appears stationary.
- HEO = Elliptical orbit.

---

## Q2. Explain the principle of Synthetic Aperture Radar (SAR) and describe the geometric distortions (foreshortening, layover, radar shadow) found in RADAR imagery.

### 1. Definition of SAR

**Synthetic Aperture Radar (SAR) is an active microwave remote sensing system that uses the movement of a platform, such as a satellite or aircraft, to simulate a large antenna and produce high-resolution radar images.**

Unlike optical sensors, SAR transmits its own microwave pulses and records the energy scattered back from Earth's surface.

### 2. Working Principle of SAR

SAR works on the principle of transmitting microwave signals and measuring their returned echoes.

**Step-by-step process:**

1. The radar antenna transmits microwave pulses towards Earth's surface.
2. The pulses interact with objects such as buildings, vegetation, soil and water.
3. A portion of the energy is scattered back towards the radar.
4. The antenna receives the returning signals.
5. The system records the signal's amplitude and phase.
6. As the satellite moves forward, it observes the same target from multiple positions.
7. Signal processing combines these observations to create a synthetic aperture and form a detailed image.

### 3. Why Is It Called Synthetic Aperture?

A physically large antenna can improve radar resolution, but it may be difficult to install on a satellite.

SAR uses the motion of the platform to combine radar observations collected from different positions. This creates the effect of a much longer antenna, known as a **synthetic aperture**.

### 4. Basic SAR Diagram

```mermaid
flowchart TD
    A[Moving Satellite with SAR] --> B[Transmits Microwave Pulses]
    B --> C[Earth Surface Target]
    C --> D[Backscattered Echo]
    D --> E[Radar Antenna Receives Signal]
    E --> F[Signal Processing]
    F --> G[SAR Image]
```

### 5. Geometric Distortions in RADAR Imagery

Radar images contain geometric distortions because radar measures distance along the direction of the incoming signal, called slant range.

Three major geometric effects are foreshortening, layover and radar shadow.

**A. Foreshortening**

Foreshortening occurs when a slope facing the radar appears compressed because the top and bottom of the slope have similar radar ranges.

Characteristics:
- The slope appears shorter than its actual ground length.
- It commonly occurs on slopes facing the radar.
- It may make mountainous terrain appear compressed.

**B. Layover**

Layover occurs when the radar signal from the top of a tall object or steep slope reaches the sensor before the signal from its base.

As a result, the top may appear displaced towards the radar-facing side and may overlap the image position of the base.

Characteristics:
- Common in steep mountainous terrain and tall buildings.
- Can cause overlapping features.
- Makes the image geometry difficult to interpret.

**C. Radar Shadow**

Radar shadow occurs when an elevated object blocks the radar signal from reaching a surface behind it.

Characteristics:
- The area receives little or no direct radar illumination.
- It appears dark in the radar image.
- Common behind mountains, hills and tall buildings.

### 6. Comparison of Geometric Distortions

| Distortion | Meaning | Typical Appearance |
|---|---|---|
| Foreshortening | Slope appears compressed | Shortened slope |
| Layover | Top appears displaced towards radar relative to base | Overlapping or reversed relief |
| Radar Shadow | Area receives little or no radar illumination | Dark region |

### 7. Conceptual Diagram

```text
                RADAR SATELLITE
                       *
                      /|
                     / |
                    /  |
                   /   |
                  /    |
                 /     |
                /      |
        Radar-facing slope
               /|
              / |
             /  |
____________/___|________________ Ground
           Foreshortening

Top of steep object may appear before its base in radar range order:
LAYOVER

Area behind an elevated object receives little or no radar illumination:
RADAR SHADOW
```

### 8. Applications of SAR

- Flood mapping.
- Forest monitoring.
- Glacier observation.
- Ground deformation monitoring.
- Earthquake studies.
- Agricultural monitoring.
- Disaster management.

### Conclusion

SAR is an active microwave imaging technology that uses platform movement to create a synthetic antenna aperture. It is useful for day-and-night Earth observation. However, radar imagery can contain geometric distortions such as foreshortening, layover and radar shadow, which must be understood during interpretation.

**Quick Revision:**
- SAR = Active microwave + Platform movement.
- Foreshortening = Compressed slope.
- Layover = Top appears before base in radar range order.
- Radar Shadow = Area blocked from radar illumination.

---

## Q3. Explain the concepts of spatial, spectral, radiometric and temporal resolution with suitable examples.

### 1. Definition of Resolution

**Resolution in remote sensing refers to the ability of a sensor to distinguish details in space, wavelength, brightness or time.**

The four major types of resolution are:

1. Spatial resolution.
2. Spectral resolution.
3. Radiometric resolution.
4. Temporal resolution.

### 2. Spatial Resolution

**Spatial resolution refers to the smallest ground area represented by one pixel in a digital satellite image.**

It is commonly expressed as ground pixel size.

Examples:
- 30 m spatial resolution means each pixel represents approximately 30 m × 30 m on the ground.
- 10 m spatial resolution means each pixel represents approximately 10 m × 10 m.

**Importance:**
- Helps identify smaller geographical features.
- Important for urban mapping.
- Useful for road and building identification.

A smaller pixel size generally provides finer spatial detail, although actual feature detection also depends on sensor quality and image conditions.

### 3. Spectral Resolution

**Spectral resolution refers to the ability of a sensor to distinguish between different wavelength intervals of the electromagnetic spectrum.**

A sensor with more and narrower spectral bands generally provides greater spectral detail.

Examples:
- Panchromatic sensor: One broad spectral band.
- Multispectral sensor: Several separate spectral bands.
- Hyperspectral sensor: Many narrow, closely spaced spectral bands.

**Importance:**
- Helps distinguish different materials.
- Supports vegetation analysis.
- Useful for mineral identification.
- Helps identify water and soil properties.

### 4. Radiometric Resolution

**Radiometric resolution refers to the ability of a sensor to distinguish small differences in the intensity of incoming electromagnetic radiation.**

It is commonly expressed in bits.

For an n-bit sensor, the number of possible digital levels is:

\[
2^n
\]

Examples:

| Bit Depth | Number of Digital Levels |
|---|---:|
| 8-bit | 256 |
| 10-bit | 1,024 |
| 12-bit | 4,096 |
| 16-bit | 65,536 |

A 12-bit sensor can represent 4,096 digital levels, allowing finer quantisation of signal intensity than an 8-bit sensor.

### 5. Temporal Resolution

**Temporal resolution refers to how frequently a satellite sensor observes the same geographical location.**

It is associated with the revisit period.

Examples:
- A sensor with a 5-day revisit interval can potentially observe the same location again after approximately five days.
- A sensor with a 16-day repeat cycle provides less frequent repeated coverage.

**Importance:**
- Monitoring crop growth.
- Tracking floods.
- Detecting deforestation.
- Observing seasonal changes.
- Monitoring disasters.

### 6. Comparison of Four Resolutions

| Resolution | Measures | Example |
|---|---|---|
| Spatial | Ground detail or pixel size | 10 m pixel |
| Spectral | Number and width of wavelength bands | Multispectral sensor |
| Radiometric | Ability to distinguish intensity levels | 12-bit sensor |
| Temporal | Frequency of repeated observation | 5-day revisit |

### 7. Visualisation

```mermaid
flowchart TD
    A[Remote Sensing Resolution] --> B[Spatial]
    A --> C[Spectral]
    A --> D[Radiometric]
    A --> E[Temporal]

    B --> F[Ground Detail]
    C --> G[Wavelength Detail]
    D --> H[Brightness Detail]
    E --> I[Time Frequency]
```

### 8. Practical Example: Agricultural Monitoring

A satellite used for crop monitoring may have:

- Spatial resolution to identify individual agricultural fields.
- Spectral resolution to distinguish healthy vegetation from other land covers.
- Radiometric resolution to detect small changes in reflected energy.
- Temporal resolution to observe crop development at different growth stages.

### Conclusion

Spatial, spectral, radiometric and temporal resolutions describe four different capabilities of a remote sensing sensor. Understanding these resolutions helps in selecting the correct satellite data for a particular application.

**Quick Revision:**
- Spatial = Where and how much ground detail?
- Spectral = Which wavelengths?
- Radiometric = How many brightness levels?
- Temporal = How often?

---

## Q4. Describe the sensors used in the Landsat, SPOT and IRS satellite series.

### 1. Introduction

Landsat, SPOT and IRS are important satellite programmes used for Earth observation.

They provide multispectral, panchromatic and other forms of imagery for mapping, environmental monitoring, agriculture and resource management.

### 2. Landsat Satellite Series

The Landsat programme is operated through cooperation between NASA and the US Geological Survey (USGS).

It provides long-term observations of Earth's land surface.

**Important Landsat Sensors**

**A. Multispectral Scanner (MSS)**

- Used on early Landsat missions.
- Records multiple visible and near-infrared bands.
- Historically important for land-use and vegetation mapping.
- Uses across-track scanning.

**B. Thematic Mapper (TM)**

- Used on Landsat 4 and Landsat 5.
- Records visible, near-infrared, shortwave-infrared and thermal information.
- Provides 30 m resolution for most reflective bands and 120 m for its original thermal band.
- Uses a whisk-broom scanning system.

**C. Enhanced Thematic Mapper Plus (ETM+)**

- Used on Landsat 7.
- Provides multispectral and panchromatic data.
- Includes a 15 m panchromatic band.
- Includes a thermal band.
- Provides 30 m multispectral bands.

**D. Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS)**

- Used on Landsat 8 and Landsat 9.
- OLI records visible, near-infrared and shortwave-infrared information.
- TIRS records thermal infrared information.
- Most OLI multispectral bands have 30 m resolution.
- The panchromatic band has 15 m resolution.
- Thermal data are acquired at 100 m native resolution and distributed in products resampled to 30 m.

### 3. SPOT Satellite Series

SPOT stands for **Satellite Pour l'Observation de la Terre**.

It is a French Earth-observation satellite programme.

Important sensors include:

**A. HRV (High Resolution Visible)**

- Used on early SPOT satellites.
- Provides panchromatic and multispectral imagery.
- Uses a push-broom scanning system.
- Supports detailed land observation.

**B. HRVIR (High Resolution Visible and Infrared)**

- Adds shortwave-infrared capability.
- Useful for vegetation and land-cover monitoring.

**C. HRG (High Resolution Geometric)**

- Used on SPOT 5.
- Provides high-resolution panchromatic and multispectral data.
- Useful for detailed mapping and resource monitoring.

**D. Vegetation Instrument**

- Designed for large-area, frequent observation.
- Useful for global vegetation monitoring.
- Provides coarser spatial resolution than the high-resolution mapping instruments.

### 4. IRS Satellite Series

IRS stands for **Indian Remote Sensing Satellite**.

It is India's Earth-observation satellite programme developed for natural-resource monitoring and mapping.

Important sensors include:

**A. LISS (Linear Imaging Self-Scanning Sensor)**

Different versions include LISS-I, LISS-II, LISS-III and LISS-IV.

- Used for multispectral observation.
- Useful for agriculture and land-cover mapping.
- Provides different spatial resolutions depending on the sensor generation.

**B. PAN (Panchromatic Sensor)**

- Records a broad wavelength range in one band.
- Provides high spatial resolution.
- Useful for detailed mapping.

**C. WiFS (Wide Field Sensor)**

- Covers a wide geographical area.
- Provides frequent observations.
- Useful for vegetation and agricultural monitoring.

**D. AWiFS (Advanced Wide Field Sensor)**

- Provides wide-area multispectral observations.
- Useful for crop assessment and natural-resource monitoring.

**E. Cartosat Sensors**

- Designed mainly for cartographic and high-resolution mapping applications.
- Used for topographic mapping and urban planning.
- Some Cartosat missions provide stereo imaging capabilities.

### 5. Comparison of Landsat, SPOT and IRS

| Satellite Series | Country / Programme | Important Sensors | Major Applications |
|---|---|---|---|
| Landsat | United States | MSS, TM, ETM+, OLI, TIRS | Land cover, vegetation, thermal studies |
| SPOT | France | HRV, HRVIR, HRG, Vegetation | High-resolution mapping, vegetation monitoring |
| IRS | India | LISS, PAN, WiFS, AWiFS, Cartosat sensors | Agriculture, natural resources, mapping |

### 6. Visualisation

```mermaid
flowchart TD
    A[Earth Observation Satellites] --> B[Landsat]
    A --> C[SPOT]
    A --> D[IRS]

    B --> E[MSS, TM, ETM+, OLI, TIRS]
    C --> F[HRV, HRVIR, HRG, Vegetation]
    D --> G[LISS, PAN, WiFS, AWiFS, Cartosat]

    E --> H[Land and Thermal Studies]
    F --> I[High Resolution Mapping]
    G --> J[Indian Resource Mapping]
```

### 7. Applications

- Agricultural monitoring.
- Forest-cover mapping.
- Water-resource management.
- Urban development.
- Geological mapping.
- Disaster assessment.
- Environmental monitoring.

### Conclusion

Landsat, SPOT and IRS are important Earth-observation satellite programmes. Their sensors provide different spatial, spectral and temporal capabilities to support mapping, agriculture, environmental studies and natural-resource management.

**Quick Revision:**
- Landsat = MSS, TM, ETM+, OLI and TIRS.
- SPOT = HRV, HRVIR and HRG.
- IRS = LISS, PAN, WiFS, AWiFS and Cartosat.

---

## Q5. Explain the geometrical characteristics of RADAR imagery, including slant range, foreshortening, layover and radar shadow.

### 1. Introduction

RADAR imagery has different geometric characteristics from ordinary optical satellite imagery because RADAR measures the distance travelled by microwave signals between the sensor and the target.

The geometry of radar imaging is mainly described using range and azimuth directions.

### 2. Slant Range

**Slant range is the direct distance between the radar antenna and a target on Earth's surface, measured along the radar signal path.**

Characteristics:
- It is measured along the line of sight.
- Targets closer to the radar appear at shorter slant ranges.
- Targets farther from the radar appear at longer slant ranges.
- It is different from ground range, which measures horizontal distance on the Earth's surface.

### 3. Ground Range

Ground range is the horizontal distance between a target and the point directly beneath the radar platform, measured across the ground in the range direction.

It is used to represent the horizontal separation of features on the surface.

### 4. Foreshortening

Foreshortening occurs when the radar-facing slope is compressed in the image because the top and bottom of the slope have similar radar ranges.

It makes the slope appear shorter than its actual ground length.

### 5. Layover

Layover occurs when the radar echo from the top of a tall object or steep slope is received before the echo from its base.

The top may therefore appear displaced towards the radar-facing side.

### 6. Radar Shadow

Radar shadow occurs when an elevated object blocks the radar signal from reaching the surface behind it.

The shadowed region receives little or no direct radar illumination and appears dark.

### 7. Comparison Table

| Feature | Definition | Cause | Appearance |
|---|---|---|---|
| Slant Range | Direct sensor-to-target distance | Radar geometry | Distance along radar line of sight |
| Ground Range | Horizontal surface distance | Ground projection | Horizontal distance |
| Foreshortening | Compression of a slope | Similar radar ranges for slope points | Shortened slope |
| Layover | Top appears displaced towards radar relative to base | Top echo arrives first | Reversed or overlapping relief |
| Radar Shadow | Area blocked from radar illumination | Obstruction by elevated terrain | Dark area |

### 8. Visualisation

```mermaid
flowchart TD
    A[RADAR Image Geometry] --> B[Range Direction]
    A --> C[Azimuth Direction]
    B --> D[Slant Range]
    B --> E[Ground Range]
    B --> F[Foreshortening]
    B --> G[Layover]
    B --> H[Radar Shadow]
```

### 9. Importance of Understanding Radar Geometry

- Helps interpret mountainous regions.
- Supports accurate topographic analysis.
- Helps identify areas affected by radar shadow.
- Reduces errors in surface-feature mapping.
- Helps choose appropriate viewing geometry for SAR data.

### Conclusion

RADAR imagery is influenced by the sensor's viewing geometry and the shape of Earth's surface. Slant range and ground range describe radar distances, while foreshortening, layover and radar shadow are important geometric effects that influence image interpretation.

**Quick Revision:** Slant Range = Sensor-to-target distance; Foreshortening = Compression; Layover = Top displaced towards radar; Shadow = No direct radar illumination.

---

## Q6. Compare active and passive microwave remote sensing systems, giving examples of RADAR and radiometer sensors.

### 1. Introduction

Microwave remote sensing uses microwave wavelengths to study Earth's surface and atmosphere.

It is divided into active and passive microwave remote sensing according to the source of energy.

### 2. Active Microwave Remote Sensing

**Active microwave remote sensing uses a sensor that generates and transmits microwave energy towards a target and measures the returned signal.**

The most common example is RADAR.

Working:
1. The radar antenna generates microwave pulses.
2. Pulses are transmitted towards Earth's surface.
3. Surface objects scatter the incoming energy.
4. Some energy returns towards the sensor.
5. The sensor records the returned signal.
6. The data is processed to create a radar image.

**Examples:**
- Sentinel-1 SAR.
- RADARSAT.
- ALOS PALSAR.
- Synthetic Aperture Radar.

**Applications:**
- Flood mapping.
- Soil-moisture monitoring.
- Forest observation.
- Glacier monitoring.
- Surface deformation studies.

### 3. Passive Microwave Remote Sensing

**Passive microwave remote sensing detects naturally emitted microwave radiation from Earth's surface and atmosphere without transmitting its own microwave energy.**

The main instrument is a microwave radiometer.

Working:
1. Earth's surface and atmosphere emit microwave radiation.
2. A radiometer receives the naturally emitted energy.
3. The sensor measures the intensity of the radiation.
4. The measured data is processed to estimate surface or atmospheric properties.

**Examples:**
- AMSR2.
- SMAP radiometer.
- SSM/I.
- Other microwave radiometers.

**Applications:**
- Soil-moisture estimation.
- Sea-surface temperature studies.
- Sea-ice monitoring.
- Atmospheric water-vapour analysis.
- Global weather and climate research.

### 4. Difference Between Active and Passive Microwave Systems

| Active Microwave | Passive Microwave |
|---|---|
| Generates its own microwave energy | Detects naturally emitted microwave energy |
| Transmits and receives signals | Only receives radiation |
| Measures returned backscatter | Measures natural microwave emission |
| Example: RADAR and SAR | Example: Microwave radiometer |
| Useful for surface structure and roughness | Useful for moisture and thermal emission studies |
| Can provide high-resolution imagery | Often provides broader-area measurements |

### 5. RADAR and Radiometer

**RADAR (Radio Detection and Ranging)**

- An active sensing system.
- Transmits microwave signals.
- Measures returned echoes.
- Provides information about surface scattering and geometry.

**Radiometer**

- A passive sensing instrument.
- Measures naturally emitted electromagnetic radiation.
- Helps estimate temperature, moisture and atmospheric properties.

### 6. Visualisation

```mermaid
flowchart TD
    A[Microwave Remote Sensing] --> B[Active System]
    A --> C[Passive System]

    B --> D[Transmit Microwave Energy]
    D --> E[Target Scattering]
    E --> F[Receive Backscatter]
    F --> G[RADAR / SAR]

    C --> H[Natural Microwave Emission]
    H --> I[Receive Radiation]
    I --> J[Microwave Radiometer]
```

### 7. Example: Soil-Moisture Monitoring

- Active SAR systems use backscatter changes to study soil and surface conditions.
- Passive microwave radiometers measure natural emission, which can be used to estimate near-surface soil moisture.

### Conclusion

Active microwave systems transmit their own energy and measure the returned signal, whereas passive microwave systems detect naturally emitted radiation. RADAR and radiometers are important instruments used for Earth observation, weather studies and environmental monitoring.

**Quick Revision:** Active Microwave = RADAR; Passive Microwave = Radiometer.

---

## Q7. Compare sun-synchronous and geosynchronous satellites in a tabular form and state their applications.

### 1. Sun-Synchronous Satellites

**A sun-synchronous satellite is a satellite that follows a near-polar orbit designed to pass over a given location at approximately the same local solar time on successive visits.**

Characteristics:
- Usually operates in Low Earth Orbit.
- Travels in a near-polar path.
- Maintains similar local solar illumination conditions.
- Useful for comparing images captured on different dates.

Examples:
- Landsat.
- Sentinel-2.
- Many IRS satellites.

Applications:
- Agriculture.
- Forest monitoring.
- Land-use mapping.
- Environmental monitoring.
- Change detection.

### 2. Geosynchronous Satellites

**A geosynchronous satellite has an orbital period equal to Earth's rotation period relative to the stars, approximately 23 hours 56 minutes.**

Its orbit may be inclined or elliptical.

A special case is a geostationary satellite, which has a circular equatorial orbit and appears fixed over one point on Earth.

Characteristics:
- High orbital altitude, approximately 35,786 km for geostationary orbit.
- Orbital period matches Earth's rotation.
- Provides repeated viewing of the same broad region.
- Particularly useful for weather and communication applications.

Examples:
- INSAT.
- GOES.
- Meteosat.

### 3. Difference Between Sun-Synchronous and Geosynchronous Satellites

| Sun-Synchronous | Geosynchronous |
|---|---|
| Usually a near-polar LEO orbit | Orbit period matches Earth's rotation |
| Passes over locations at approximately the same local solar time | Returns to the same Earth-relative orbital position each sidereal day |
| Provides consistent illumination | Provides repeated regional viewing |
| Covers different regions as Earth rotates beneath the orbit | Can provide long-duration viewing of a region |
| Commonly used for Earth-resource mapping | Commonly used for weather and communication |
| Example: Landsat | Example: INSAT |

**Important distinction:** Every geostationary satellite is geosynchronous, but not every geosynchronous satellite is geostationary.

### 4. Applications

**Sun-Synchronous Satellites**
- Land-cover classification.
- Crop monitoring.
- Forest mapping.
- Glacier monitoring.
- Environmental change detection.

**Geosynchronous Satellites**
- Weather forecasting.
- Cyclone tracking.
- Communication.
- Television broadcasting.
- Continuous observation of large regions.

### 5. Visualisation

```mermaid
flowchart TD
    A[Satellite Orbits] --> B[Sun-Synchronous]
    A --> C[Geosynchronous]

    B --> D[Near-Polar LEO]
    D --> E[Consistent Local Solar Time]
    E --> F[Land and Resource Mapping]

    C --> G[Orbital Period Matches Earth Rotation]
    G --> H[Repeated Regional Viewing]
    H --> I[Weather and Communication]
```

### Conclusion

Sun-synchronous satellites are especially useful for Earth-resource observation because they provide similar illumination conditions. Geosynchronous satellites are useful for repeated regional observation and communication. Geostationary satellites are a special type of geosynchronous satellite.

**Quick Revision:** Sun-Synchronous = Similar Local Solar Time; Geosynchronous = Same Earth-relative orbital position after one sidereal day; Geostationary = Appears stationary.

---

## Q8. Classify satellites based on purpose and briefly describe Earth resources, communication, weather and spy satellites.

### 1. Introduction

Satellites are artificial objects placed in orbit around Earth for different scientific, commercial, military and environmental purposes.

They can be classified according to their main application.

### 2. Types of Satellites Based on Purpose

**1. Earth Resource Satellites**

These satellites collect information about Earth's land, water, vegetation and natural resources.

Examples:
- Landsat.
- IRS.
- Sentinel-2.

Applications:
- Agricultural monitoring.
- Forest mapping.
- Water-resource management.
- Geological surveys.
- Land-use planning.

**2. Communication Satellites**

These satellites receive, amplify or process communication signals and transmit them back to Earth.

Examples:
- INSAT.
- GSAT.
- Intelsat.

Applications:
- Television broadcasting.
- Telephone communication.
- Internet services.
- Satellite-based communication.
- Emergency communication.

**3. Weather Satellites**

These satellites observe atmospheric conditions, clouds, storms and weather systems.

Examples:
- INSAT meteorological missions.
- GOES.
- Meteosat.

Applications:
- Weather forecasting.
- Cyclone tracking.
- Cloud monitoring.
- Rainfall estimation.
- Climate observation.

**4. Spy or Reconnaissance Satellites**

These satellites are used for national-security and defence-related observation and intelligence collection.

They may use optical, infrared or radar sensors.

Applications:
- Strategic observation.
- Monitoring military-related activities.
- Border and security surveillance.
- Intelligence gathering.

### 3. Comparison Table

| Satellite Type | Main Purpose | Example | Major Application |
|---|---|---|---|
| Earth Resource | Study Earth's surface and resources | Landsat, IRS | Agriculture and forestry |
| Communication | Transfer communication signals | INSAT, GSAT | Television and internet |
| Weather | Observe atmosphere and weather | GOES, Meteosat | Forecasting and cyclone tracking |
| Spy / Reconnaissance | Defence-related observation | Reconnaissance satellites | Security and intelligence |

### 4. Visualisation

```mermaid
flowchart TD
    A[Satellites Based on Purpose] --> B[Earth Resource]
    A --> C[Communication]
    A --> D[Weather]
    A --> E[Spy / Reconnaissance]

    B --> F[Land and Water Monitoring]
    C --> G[Television and Internet]
    D --> H[Forecasting and Storm Tracking]
    E --> I[Security and Intelligence]
```

### 5. Importance of Satellites

- Support scientific research.
- Improve communication.
- Help predict weather conditions.
- Support natural-resource management.
- Improve disaster preparedness.
- Contribute to national security.

### Conclusion

Satellites are classified according to their purpose into Earth-resource, communication, weather and reconnaissance satellites. Each category performs specialised tasks and contributes to science, society, economic development and national security.

**Quick Revision:** Earth Resource = Earth; Communication = Signals; Weather = Atmosphere; Spy = Defence and Intelligence.

---

## Q9. Differentiate between across-track and along-track scanners with neat diagrams.

### 1. Introduction

Remote sensing scanners collect reflected or emitted electromagnetic radiation from Earth's surface and convert it into image data.

Two important scanning methods are:

1. Across-track scanning.
2. Along-track scanning.

### 2. Across-Track Scanner (Whisk-Broom Scanner)

**An across-track scanner collects data by scanning the ground perpendicular to the direction of satellite movement.**

It is also called a whisk-broom scanner.

**Working:**

1. The satellite moves forward along its orbit.
2. An oscillating or rotating mirror scans the ground from side to side.
3. The detector records energy from successive ground positions.
4. Each side-to-side scan produces a line of image data.
5. Successive scan lines are combined to form an image.

**Characteristics:**
- Uses a moving scanning mirror.
- Scans perpendicular to platform movement.
- Uses detectors that record energy from the scan path.
- Can be affected by mechanical scanner limitations.

**Examples:**
- Landsat MSS.
- Landsat TM.

### 3. Along-Track Scanner (Push-Broom Scanner)

**An along-track scanner collects data using a linear array of detectors arranged across the ground track while the satellite moves forward.**

It is also called a push-broom scanner.

**Working:**

1. A line of detectors observes a strip across the ground.
2. The satellite moves forward.
3. The detector array records successive ground lines.
4. The lines are combined to form a continuous image.

**Characteristics:**
- Uses a linear detector array.
- Does not require an oscillating scanning mirror.
- Records an entire line at once.
- Each detector observes a particular ground position across the swath.

**Examples:**
- SPOT HRV.
- Sentinel-2 MSI.
- Many modern Earth-observation optical sensors.

### 4. Difference Between Across-Track and Along-Track Scanners

| Across-Track Scanner | Along-Track Scanner |
|---|---|
| Also called whisk-broom | Also called push-broom |
| Uses an oscillating mirror | Uses a linear detector array |
| Scans perpendicular to satellite movement | Detector array spans across the track as satellite moves forward |
| Records successive points using scanning motion | Records a full line of ground data at once |
| Has moving optical scanning components | Generally avoids a moving scanning mirror |
| Example: Landsat TM | Example: SPOT HRV |

### 5. Diagrams

**Across-Track / Whisk-Broom**

```text
        Satellite Movement
                ----->

           [ Satellite ]
                |
          Oscillating Mirror
             /     \
            /       \
           /         \
          v           v
       Left Scan   Right Scan

Ground:  <------------------->
          Side-to-side scanning
```

**Along-Track / Push-Broom**

```text
        Satellite Movement
                ----->

           [ Satellite ]
          [Linear Detector Array]
             | | | | |
             v v v v v

Ground:  =====================
          Successive image lines
```

### 6. Visualisation

```mermaid
flowchart TD
    A[Scanning Systems] --> B[Across-Track]
    A --> C[Along-Track]

    B --> D[Oscillating Mirror]
    D --> E[Side-to-Side Scanning]

    C --> F[Linear Detector Array]
    F --> G[Successive Lines as Platform Moves]
```

### Conclusion

Across-track scanners use a moving mirror to scan the ground perpendicular to the satellite's movement, while along-track scanners use a linear detector array to capture successive ground lines. Both methods are important for acquiring satellite imagery.

**Quick Revision:** Whisk-Broom = Moving Mirror; Push-Broom = Linear Detector Array.

---

## Q10. Explain radar backscattering and speckle in radar images.

### 1. Meaning of Radar Backscattering

**Radar backscattering is the portion of transmitted microwave energy that is scattered back towards the radar sensor after interacting with a surface or object.**

It is a fundamental concept in microwave remote sensing because the returned signal provides information about surface characteristics.

### 2. Factors Affecting Radar Backscattering

**1. Surface Roughness**

- Smooth surfaces may reflect energy away from the radar.
- Rough surfaces may scatter more energy back towards the sensor, depending on wavelength and viewing geometry.

**2. Dielectric Properties**

Dielectric properties describe how a material interacts with an electromagnetic field.

They are influenced by:
- Moisture content.
- Material composition.
- Electrical properties.

Wet soil often has a higher dielectric constant than dry soil and may produce stronger backscatter under otherwise comparable conditions.

**3. Incidence Angle**

The incidence angle is the angle between the incoming radar beam and the surface normal.

Changes in incidence angle can affect the amount of energy returned to the sensor.

**4. Wavelength or Radar Band**

Different radar wavelengths interact with surface objects differently.

Examples:
- X-band has relatively short wavelengths.
- C-band has intermediate wavelengths.
- L-band has longer wavelengths.
- P-band has even longer wavelengths.

Longer wavelengths can interact with larger surface structures and may penetrate vegetation canopies more deeply under suitable conditions.

**5. Surface Geometry**

Buildings, trees, slopes and other objects can produce different scattering patterns.

### 3. Types of Radar Scattering

**A. Specular Reflection**

- Occurs on smooth surfaces.
- Energy is reflected mainly away from the radar.
- Often produces low backscatter.

Example: Calm water under suitable radar viewing geometry.

**B. Diffuse Scattering**

- Occurs on rough surfaces.
- Energy is scattered in many directions.
- Some energy returns towards the radar.

Example: Rough soil or rough natural surfaces.

**C. Volume Scattering**

- Occurs when microwave energy interacts with many objects within a volume.
- Common in vegetation canopies.
- Energy is scattered multiple times.

Example: Forest vegetation.

**D. Double-Bounce Scattering**

- Occurs when radar energy reflects between two surfaces, such as a building wall and the ground.
- Can produce strong backscatter.

Example: Urban buildings.

### 4. Meaning of Speckle

**Speckle is a granular or salt-and-pepper-like pattern commonly observed in coherent radar images because of interference among radar signals scattered from many small targets within a resolution cell.**

It is a form of multiplicative noise.

### 5. Causes of Speckle

1. Radar systems use coherent electromagnetic waves.
2. A single image pixel may contain signals from many small scatterers.
3. These signals have different phases.
4. Their combination may be constructive or destructive.
5. This creates bright and dark variations in the radar image.

### 6. Effects of Speckle

- Makes radar images appear grainy.
- Reduces visual clarity.
- Makes feature identification more difficult.
- Can affect classification and measurement.
- Can reduce the accuracy of some image-analysis methods.

### 7. Methods to Reduce Speckle

**1. Spatial Filtering**

Filters such as Lee, Frost and Gamma-MAP can reduce speckle while trying to preserve edges.

**2. Multi-Looking**

Combines multiple independent looks to reduce speckle variation.

**3. Temporal Averaging**

Uses multiple observations of the same area when suitable data is available.

**4. Image Processing**

Advanced filtering and statistical techniques can improve radar-image quality.

### 8. Difference Between Backscatter and Speckle

| Radar Backscatter | Speckle |
|---|---|
| Returned microwave energy | Granular variation in coherent radar imagery |
| Contains information about surface properties | Arises from interference among scattered signals |
| Used for surface interpretation | Often treated as image noise |
| Depends on roughness, moisture and geometry | Depends on coherent signal interference |
| Important information in SAR | Can make SAR interpretation more difficult |

### 9. Visualisation

```mermaid
flowchart TD
    A[RADAR Transmits Microwave Energy] --> B[Interaction with Surface]
    B --> C[Scattering]
    C --> D[Backscatter Received by Sensor]
    D --> E[Processed Radar Image]
    E --> F[Surface Information]

    E --> G[Speckle]
    G --> H[Spatial Filtering]
    H --> I[Improved Image Appearance]
```

### 10. Applications of Backscatter Analysis

- Flood mapping.
- Forest structure analysis.
- Soil-moisture estimation.
- Urban mapping.
- Agricultural monitoring.
- Surface-change detection.

### Conclusion

Radar backscattering provides information about surface roughness, moisture, dielectric properties and geometry. Speckle is a granular interference pattern found in coherent radar images. Understanding both concepts is essential for accurate SAR image interpretation and processing.

**Quick Revision:**
- Backscatter = Energy returned towards radar.
- Specular = Smooth surface, energy reflected away from radar in many viewing conditions.
- Diffuse = Rough surface, energy scattered in many directions.
- Volume = Scattering within vegetation or material.
- Double Bounce = Reflection between two surfaces.
- Speckle = Granular interference pattern.

---

# Unit 2 – Last-Minute Revision Sheet

| Topic | Important Point |
|---|---|
| Optical Remote Sensing | Uses visible and infrared radiation |
| Microwave Remote Sensing | Uses microwave wavelengths |
| SAR | Active microwave imaging system |
| LEO | Low Earth Orbit |
| SSO | Similar local solar time |
| GEO | Geostationary orbit is approximately 35,786 km above the equator |
| HEO | Highly elliptical orbit |
| Spatial Resolution | Ground pixel size |
| Spectral Resolution | Number and width of wavelength bands |
| Radiometric Resolution | Ability to distinguish intensity levels |
| Temporal Resolution | Frequency of repeated observation |
| Landsat MSS | Multispectral Scanner |
| Landsat TM | Thematic Mapper |
| Landsat ETM+ | Enhanced Thematic Mapper Plus |
| Landsat OLI | Operational Land Imager |
| Landsat TIRS | Thermal Infrared Sensor |
| SPOT HRV | High Resolution Visible |
| IRS LISS | Linear Imaging Self-Scanning Sensor |
| PAN | Panchromatic |
| WiFS | Wide Field Sensor |
| AWiFS | Advanced Wide Field Sensor |
| Slant Range | Direct distance from sensor to target |
| Ground Range | Horizontal distance on ground |
| Foreshortening | Slope compression |
| Layover | Top appears displaced towards radar relative to base |
| Radar Shadow | Area blocked from radar illumination |
| Active Microwave | RADAR |
| Passive Microwave | Radiometer |
| Across-Track | Whisk-broom; oscillating mirror |
| Along-Track | Push-broom; linear detector array |
| Backscatter | Returned radar energy |
| Speckle | Granular interference pattern |

## Important Differences for Exams

### 1. Optical vs Microwave

| Optical | Microwave |
|---|---|
| Visible and infrared wavelengths | Microwave wavelengths |
| Often affected by clouds | Many microwave systems work through clouds |
| Useful for spectral identification | Useful for surface structure and moisture |
| Landsat, Sentinel-2 | Sentinel-1, ALOS PALSAR |

### 2. Four Types of Resolution

| Type | Remember |
|---|---|
| Spatial | Size |
| Spectral | Wavelength |
| Radiometric | Brightness |
| Temporal | Time |

### 3. Active vs Passive Microwave

| Active | Passive |
|---|---|
| Transmits own energy | Detects natural emission |
| RADAR | Radiometer |
| Measures backscatter | Measures brightness temperature / emitted signal |

### 4. Whisk-Broom vs Push-Broom

| Whisk-Broom | Push-Broom |
|---|---|
| Moving mirror | Linear detector array |
| Across-track | Along-track |
| Landsat TM | SPOT HRV |

## Important Diagrams to Practise

1. Satellite orbit classification.
2. SAR working principle.
3. Foreshortening, layover and radar shadow.
4. Four types of resolution.
5. Active versus passive microwave systems.
6. Across-track versus along-track scanners.
7. Radar backscatter and speckle.

---

## Exam Preparation Strategy for Units 1 and 2

**Prioritise these topics for diagram-based answers:**

| Priority | Unit 1 | Unit 2 |
|---|---|---|
| High | Seven elements of remote sensing | SAR principle and distortions |
| High | Atmospheric scattering | Four types of resolution |
| High | Spectral signatures | Satellite sensors |
| High | Specular and diffuse reflection | Across-track and along-track scanners |
| Medium | Planck and Stefan-Boltzmann laws | Satellite orbits |
| Medium | Atmospheric windows | Backscatter and speckle |
| Medium | Synoptivity and repetitivity | Active and passive microwave |

**How to present an answer in the exam:**

1. Start with a precise definition.
2. Explain each concept using numbered headings.
3. Include equations and define every symbol.
4. Draw a labelled diagram wherever possible.
5. Add a practical remote-sensing example.
6. End with a short conclusion.


# Unit 4: Image Interpretation and Integrated Applications of RS & GIS

## Q1. Explain the elements of visual image interpretation with examples.

### Definition

Visual image interpretation is the process of identifying and understanding objects and features in satellite images or aerial photographs using their visual characteristics.

It helps identify features such as forests, rivers, roads, buildings, agricultural land, and water bodies.

### Elements of Visual Image Interpretation

There are seven major elements:

#### 1. Tone and Colour

- Tone refers to the relative brightness or darkness of an object.
- Colour refers to the visible colour of an object in an image.
- Different objects reflect electromagnetic energy differently.

Example: Water often appears dark in many near-infrared images because it absorbs much of the incoming energy.

#### 2. Texture

Texture refers to the frequency of tonal variation in an image.

Types:
- Smooth texture: Water bodies and open fields.
- Rough texture: Dense forests and built-up areas.

#### 3. Shape

Shape refers to the external form or outline of an object.

Example:
- Airports often have long runways.
- Agricultural fields may have rectangular shapes.
- Rivers have irregular, winding shapes.

#### 4. Size

Size refers to the dimensions of an object in an image.

Example: A large industrial building can be distinguished from a small residential structure using its image dimensions and context.

#### 5. Pattern

Pattern refers to the spatial arrangement or repetition of objects.

Example:
- Regular rows of trees may indicate an orchard.
- A grid-like arrangement of roads may indicate planned urban development.

#### 6. Shadow

Shadows provide information about the height, shape, and orientation of objects.

Example: Tall buildings and towers produce noticeable shadows.

#### 7. Site and Association

- **Site:** Refers to the geographical location or topographic position of an object.
- **Association:** Refers to the relationship of an object with nearby features.

Example: A harbour is generally associated with a coastline and water bodies.

### Diagram

```mermaid
flowchart TD
    A["Visual Image Interpretation"] --> B["Tone and Colour"]
    A --> C["Texture"]
    A --> D["Shape"]
    A --> E["Size"]
    A --> F["Pattern"]
    A --> G["Shadow"]
    A --> H["Site and Association"]
    B --> I["Feature Identification"]
    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```

### Applications

- Forest mapping.
- Urban land-use mapping.
- Agricultural monitoring.
- Water body identification.
- Disaster assessment.

**Conclusion:** Visual image interpretation uses tone, colour, texture, shape, size, pattern, shadow, site, and association to identify and classify geographical features.

---

## Q2. Differentiate between supervised and unsupervised image classification techniques.

### Definition of Image Classification

Image classification is the process of assigning satellite image pixels or groups of pixels to different land-cover categories based on their spectral characteristics.

Examples of classes:
- Water.
- Forest.
- Agriculture.
- Urban areas.
- Barren land.

### 1. Supervised Classification

Supervised classification is a technique in which the user provides training samples representing known land-cover classes.

The classification algorithm learns the spectral characteristics of these samples and classifies the remaining image pixels.

**Steps:**
1. Select training samples.
2. Identify known land-cover classes.
3. Train the classification algorithm.
4. Classify image pixels.
5. Assess classification accuracy.

Example: Selecting sample pixels from known forest, water, and urban regions to classify a satellite image.

Common algorithms:
- Maximum Likelihood Classification.
- Support Vector Machine (SVM).
- Random Forest.

### 2. Unsupervised Classification

Unsupervised classification is a technique in which the software automatically groups pixels into clusters based on their spectral similarity.

The user interprets and labels these clusters after classification.

**Steps:**
1. Provide satellite image data.
2. Select the desired number of clusters or clustering settings.
3. Algorithm groups similar pixels.
4. Interpret the resulting clusters.
5. Assign meaningful land-cover labels.

Common algorithms:
- K-means.
- ISODATA.

### Diagram

```mermaid
flowchart TD
    A["Satellite Image"] --> B["Image Classification"]
    B --> C["Supervised"]
    B --> D["Unsupervised"]
    C --> E["Training Samples"]
    E --> F["Classification Algorithm"]
    D --> G["Automatic Clustering"]
    F --> H["Classified Image"]
    G --> I["Cluster Interpretation"]
    I --> H
```

### Difference between Supervised and Unsupervised Classification

| Basis | Supervised | Unsupervised |
|---|---|---|
| User involvement | Higher | Lower during clustering |
| Training samples | Required | Not required |
| Classification | Based on known samples | Based on spectral similarity |
| Output | Predicted known classes | Initial spectral clusters |
| Control | User defines training classes | User selects clustering parameters |
| Algorithms | SVM, Random Forest, Maximum Likelihood | K-means, ISODATA |

### Applications

Both methods are used for:
- Land-use and land-cover mapping.
- Forest monitoring.
- Agricultural classification.
- Urban growth analysis.
- Environmental monitoring.

**Conclusion:** Supervised classification uses user-provided training samples, while unsupervised classification automatically groups pixels based on spectral similarity.

---

## Q3. Discuss the application of integrated remote sensing and GIS in watershed management.

### Definition of Watershed

A watershed is a geographical area in which all surface water drains towards a common outlet, such as a river, lake, or reservoir.

### Role of Remote Sensing in Watershed Management

Remote sensing provides satellite and aerial data for monitoring the physical characteristics of a watershed.

It helps in:
1. Land-use and land-cover mapping.
2. Identifying vegetation cover.
3. Monitoring surface water bodies.
4. Studying soil conditions.
5. Estimating drainage patterns.
6. Monitoring changes in vegetation and land use.

### Role of GIS in Watershed Management

GIS stores, integrates, and analyzes different watershed-related datasets.

It helps in:
1. Watershed boundary delineation.
2. Drainage network analysis.
3. Slope and elevation analysis.
4. Soil and land-use overlay.
5. Identifying erosion-prone areas.
6. Selecting suitable locations for water conservation structures.

### Integration of Remote Sensing and GIS

Remote sensing supplies geographic information, while GIS integrates and analyzes that information to support watershed planning.

### Workflow

```mermaid
flowchart TD
    A["Satellite Images"] --> D["Remote Sensing Processing"]
    B["DEM Data"] --> E["GIS Database"]
    C["Soil and Rainfall Data"] --> E
    D --> E
    E --> F["Watershed Delineation"]
    F --> G["Slope and Drainage Analysis"]
    G --> H["Land Use and Soil Overlay"]
    H --> I["Erosion and Runoff Assessment"]
    I --> J["Watershed Management Plan"]
```

### Applications

**1. Soil Erosion Control**

GIS and remote sensing help identify erosion-prone areas using slope, soil, rainfall, and vegetation information.

**2. Groundwater Recharge**

They help identify suitable locations for check dams, recharge pits, and other water conservation structures.

**3. Water Resource Planning**

They support the monitoring of rivers, reservoirs, lakes, and drainage networks.

**4. Vegetation Management**

They help monitor forest cover, agricultural land, and changes in vegetation.

**5. Flood and Drought Management**

They help identify areas vulnerable to floods and water scarcity.

### Example

A watershed authority can combine:
- Satellite-derived land-cover information.
- Digital Elevation Model (DEM).
- Soil maps.
- Rainfall data.

GIS analysis can then help identify suitable locations for check dams and soil conservation measures.

**Conclusion:** Integrated remote sensing and GIS provide useful information for watershed delineation, erosion control, groundwater recharge, and sustainable water resource management.

---

## Q4. Explain the role of remote sensing and GIS in urban planning and water resources management.

Remote sensing and GIS are important technologies for monitoring urban development and managing water resources.

### A. Role in Urban Planning

Urban planning involves the planned development and management of cities and towns.

Remote sensing provides updated satellite images, while GIS helps analyze and manage geographical information.

**Applications:**

1. **Land-use Mapping:** Identifies residential, commercial, industrial, agricultural, and open areas.
2. **Urban Growth Monitoring:** Detects expansion of cities over time.
3. **Road and Transportation Planning:** Supports road network mapping and route analysis.
4. **Site Selection:** Identifies suitable locations for schools, hospitals, industries, and residential areas.
5. **Infrastructure Management:** Helps map water pipelines, electricity networks, and drainage systems.
6. **Environmental Monitoring:** Identifies loss of vegetation and changes in urban green spaces.

### B. Role in Water Resources Management

Remote sensing and GIS help monitor, assess, and manage surface water and groundwater resources.

**Applications:**

1. **Water Body Mapping:** Identifies lakes, rivers, reservoirs, and ponds.
2. **Groundwater Studies:** Helps identify potential groundwater recharge areas.
3. **Flood Monitoring:** Maps flood-affected regions.
4. **Water Quality Monitoring:** Satellite observations can help assess certain water-quality indicators, such as turbidity and chlorophyll, using appropriate sensors and validation.
5. **Irrigation Planning:** Supports the identification and monitoring of agricultural water requirements.
6. **Watershed Management:** Helps analyze drainage patterns and runoff.

### Integrated workflow

```mermaid
flowchart TD
    A["Satellite Data"] --> B["Remote Sensing Analysis"]
    B --> C["Land Use and Water Body Maps"]
    D["DEM and Field Data"] --> E["GIS Database"]
    C --> E
    E --> F["Spatial Analysis"]
    F --> G["Urban Planning"]
    F --> H["Water Resource Management"]
    G --> I["Sustainable Development"]
    H --> I
```

### Benefits

- Better land-use planning.
- Reduced environmental damage.
- Improved water resource management.
- Monitoring of urban expansion.
- Better infrastructure development.
- Support for sustainable cities.

**Conclusion:** Remote sensing and GIS support urban development and water resource management by providing updated geographic information and powerful spatial analysis tools.

---

## Q5. Explain the characteristics of digital satellite images and the concept of a Digital Number (DN).

### Definition

A digital satellite image is an image captured by a remote sensing sensor and represented in digital form as a matrix of pixels.

Each pixel stores a numerical value representing the measured response of the sensor over a particular area and spectral band.

### Characteristics of Digital Satellite Images

#### 1. Pixel

A pixel is the smallest picture element in a digital image.

Each pixel represents a portion of the Earth's surface.

#### 2. Spatial Resolution

Spatial resolution refers to the ground area represented by one pixel.

Example: A 10-metre spatial resolution image represents approximately a 10 m × 10 m ground area per pixel at nadir, subject to image geometry.

#### 3. Spectral Resolution

Spectral resolution refers to the ability of a sensor to distinguish different wavelength regions.

A sensor may record information in blue, green, red, and near-infrared bands.

#### 4. Radiometric Resolution

Radiometric resolution refers to the ability of a sensor to distinguish small differences in recorded energy.

It is commonly expressed in bits.

For example:
- 8-bit data: 2⁸ = 256 possible digital values.
- 10-bit data: 2¹⁰ = 1,024 possible digital values.
- 12-bit data: 2¹² = 4,096 possible digital values.

#### 5. Temporal Resolution

Temporal resolution refers to how frequently a satellite sensor revisits and acquires imagery of the same area.

Example: A satellite may acquire images of a location at regular revisit intervals.

### Digital Number (DN)

A **Digital Number (DN)** is the numerical value assigned to a pixel in a digital satellite image.

It represents the quantized sensor measurement for that pixel and band.

Example:

In an 8-bit image, a pixel may have a DN between 0 and 255.

- Lower DN may represent lower recorded intensity.
- Higher DN may represent higher recorded intensity.

The exact physical meaning depends on the sensor, processing level, and band.

### Conversion concept

```mermaid
flowchart TD
    A["Energy from Earth's Surface"] --> B["Sensor Detection"]
    B --> C["Signal Conversion"]
    C --> D["Quantization"]
    D --> E["Digital Number"]
    E --> F["Digital Image Pixel"]
```

### Important distinction

DN is not automatically the same as reflectance or radiance. For quantitative analysis, the digital values may need calibration and conversion using the appropriate sensor metadata.

**Conclusion:** Digital satellite images contain pixels with numerical values. Digital Numbers represent recorded pixel measurements, while spatial, spectral, radiometric, and temporal resolutions describe different image characteristics.

---

## Q6. Describe the various image enhancement techniques used in digital image processing.

### Definition

Image enhancement is the process of improving the visual quality of a digital image to make important features easier to identify and interpret.

It does not necessarily create new information; it improves the visibility of information already present in the image.

### Major Image Enhancement Techniques

### 1. Contrast Enhancement

Contrast enhancement improves the difference between dark and bright regions.

Common methods:

- Linear contrast stretch: Expands the range of pixel values.
- Histogram equalization: Redistributes pixel intensity values to improve contrast.
- Piecewise linear stretch: Enhances selected ranges of pixel values.

### 2. Spatial Filtering

Spatial filtering modifies pixel values using neighbouring pixels.

Types:

**Low-pass filter**
- Smooths the image.
- Reduces noise and small variations.
- Example: Mean filter.

**High-pass filter**
- Enhances edges and fine details.
- Useful for identifying boundaries.
- Example: Edge enhancement filters.

### 3. Band Combination

Different spectral bands are combined to create colour composite images.

Examples:
- Natural colour composite.
- False colour composite.

A common vegetation-oriented false colour composite displays near-infrared as red, red as green, and green as blue. Healthy vegetation generally appears red because of strong near-infrared reflectance.

### 4. Vegetation Indices

Vegetation indices use spectral bands to highlight vegetation characteristics.

Example: Normalized Difference Vegetation Index (NDVI).

\[
NDVI = \frac{NIR-Red}{NIR+Red}
\]

NDVI values generally range from -1 to +1.

- Higher positive values often indicate healthy green vegetation.
- Values near zero may indicate bare soil or built-up surfaces.
- Negative values often indicate water or other non-vegetated surfaces.

Interpretation depends on local conditions and sensor data.

### 5. Image Sharpening

Image sharpening improves the visibility of edges and fine spatial details.

It is useful for identifying roads, building boundaries, and other small features.

### 6. Image Smoothing

Smoothing reduces random variations and noise in images.

It is useful when preparing images for visual interpretation or further processing.

### Diagram

```mermaid
flowchart TD
    A["Input Satellite Image"] --> B["Image Enhancement"]
    B --> C["Contrast Enhancement"]
    B --> D["Spatial Filtering"]
    B --> E["Band Combination"]
    B --> F["Vegetation Indices"]
    B --> G["Sharpening and Smoothing"]
    C --> H["Enhanced Image"]
    D --> H
    E --> H
    F --> H
    G --> H
```

### Applications

- Land-cover interpretation.
- Vegetation monitoring.
- Water body identification.
- Urban feature extraction.
- Geological mapping.

**Conclusion:** Image enhancement techniques improve the visibility and interpretability of satellite images. Contrast enhancement, filtering, band combinations, and vegetation indices are widely used in digital image processing.

---

## Q7. Explain the application of remote sensing and GIS in groundwater potential zone mapping.

### Definition

Groundwater potential zone mapping is the process of identifying areas that have favourable conditions for groundwater occurrence, storage, and recharge.

Remote sensing and GIS are widely used because groundwater availability is influenced by several surface and subsurface factors.

### Important Factors Affecting Groundwater Potential

#### 1. Geology

Different rock types have different capacities to store and transmit groundwater.

Fractured and weathered rocks may provide pathways for groundwater movement.

#### 2. Geomorphology

Landforms influence water movement, infiltration, and groundwater recharge.

Example: Valley regions may have favourable groundwater conditions depending on their geology and sediments.

#### 3. Slope

Slope influences surface runoff and infiltration.

- Gentle slopes may favour infiltration.
- Steep slopes often produce faster runoff.

#### 4. Soil

Soil texture and permeability influence how easily water enters the ground.

#### 5. Land Use and Land Cover

Vegetation, agriculture, urban surfaces, and barren land affect infiltration and runoff.

#### 6. Drainage Density

Drainage density represents the total length of streams per unit area.

In many settings, lower drainage density may indicate greater infiltration, but its interpretation depends on geology, climate, and terrain.

#### 7. Rainfall

Rainfall is an important source of groundwater recharge.

### Role of Remote Sensing

Remote sensing provides information about:
- Land use and land cover.
- Geomorphology.
- Lineaments.
- Drainage networks.
- Surface water bodies.

### Role of GIS

GIS integrates thematic layers and performs spatial analysis to identify groundwater potential zones.

### Mapping workflow

```mermaid
flowchart TD
    A["Satellite Images and DEM"] --> B["Prepare Thematic Layers"]
    C["Geology and Soil Maps"] --> B
    D["Rainfall Data"] --> B
    B --> E["Slope, Drainage, LULC and Lineament Maps"]
    E --> F["Assign Weights and Ranks"]
    F --> G["Weighted Overlay Analysis"]
    G --> H["Groundwater Potential Map"]
    H --> I["Field Verification"]
```

### Weighted Overlay Method

Different thematic layers are assigned weights according to their relative importance.

A simplified weighted overlay equation is:

\[
GWP = \sum_{i=1}^{n} W_i R_i
\]

Where:

- GWP = Groundwater potential score.
- \(W_i\) = Weight assigned to the \(i^{th}\) thematic layer.
- \(R_i\) = Rank or suitability value for a location in that layer.
- \(n\) = Number of thematic layers.

The final score is divided into categories such as:
- Very high potential.
- High potential.
- Moderate potential.
- Low potential.
- Very low potential.

### Applications

- Selecting groundwater exploration sites.
- Planning artificial recharge structures.
- Rural drinking water planning.
- Drought management.
- Sustainable groundwater development.

**Conclusion:** Remote sensing provides thematic information, while GIS combines and analyzes different groundwater-related factors to prepare groundwater potential zone maps. Field verification is important before actual groundwater development.

---

## Q8. Discuss the applications of remote sensing and GIS in flood inundation mapping and water resources management.

### Definition of Flood Inundation Mapping

Flood inundation mapping is the process of identifying and representing areas covered by floodwater.

Remote sensing and GIS help monitor flood extent, identify affected regions, and support disaster management.

### Role of Remote Sensing in Flood Mapping

1. **Flood Extent Detection:** Satellite imagery helps identify water-covered areas.
2. **Flood Monitoring:** Repeated satellite observations help monitor flood expansion and recession.
3. **Damage Assessment:** Helps identify affected settlements, agricultural land, and infrastructure.
4. **Surface Water Mapping:** Monitors changes in rivers, lakes, and reservoirs.
5. **SAR-based Flood Mapping:** Synthetic Aperture Radar can acquire useful imagery during cloudy conditions and at night, making it valuable during flood events.

### Role of GIS in Flood Mapping

GIS integrates satellite images with geographic datasets to analyze flood risk and impacts.

It helps in:
- Mapping flood-prone areas.
- Overlaying flood extent with settlements and roads.
- Identifying vulnerable infrastructure.
- Calculating affected land areas.
- Supporting evacuation and relief planning.

### Flood mapping workflow

```mermaid
flowchart TD
    A["Satellite Images"] --> B["Flood Water Extraction"]
    C["DEM and River Data"] --> D["GIS Integration"]
    E["Road and Settlement Maps"] --> D
    B --> D
    D --> F["Flood Inundation Map"]
    F --> G["Damage and Risk Assessment"]
    G --> H["Relief and Evacuation Planning"]
```

### Applications in Water Resources Management

1. **Reservoir Monitoring:** Tracks changes in reservoir water spread.
2. **River Monitoring:** Helps monitor river channels and changes in water extent.
3. **Watershed Planning:** Supports watershed boundary and drainage analysis.
4. **Irrigation Management:** Helps monitor agricultural land and surface water availability.
5. **Drought Monitoring:** Supports the identification of changing surface water and vegetation conditions.
6. **Water Body Inventory:** Helps prepare maps of lakes, ponds, rivers, and reservoirs.

### Benefits

- Faster flood assessment.
- Better disaster response.
- Identification of vulnerable areas.
- Improved water resource planning.
- Support for sustainable management.

**Conclusion:** Remote sensing and GIS are valuable for flood inundation mapping, damage assessment, and water resource management. They provide timely geographic information for disaster preparedness and planning.

---

## Q9. Explain the role of remote sensing and GIS in urban sprawl monitoring and site suitability analysis.

### 1. Urban Sprawl

Urban sprawl refers to the expansion of urban areas into surrounding rural or undeveloped land.

It may lead to:
- Loss of agricultural land.
- Reduction in vegetation.
- Increased traffic congestion.
- Environmental degradation.
- Increased pressure on infrastructure.

### Role of Remote Sensing in Urban Sprawl Monitoring

Remote sensing provides satellite images from different time periods.

By comparing these images, changes in urban land cover can be identified.

Example:
Comparing satellite images from 2015 and 2025 can help identify the expansion of built-up areas.

### Role of GIS in Urban Sprawl Monitoring

GIS helps:
- Compare land-use maps from different years.
- Calculate the increase in built-up area.
- Identify the direction of urban growth.
- Analyze the conversion of agricultural and forest land into urban areas.
- Prepare urban growth maps.

### Urban sprawl monitoring workflow

```mermaid
flowchart TD
    A["Satellite Image - Year 1"] --> C["Land Use Classification"]
    B["Satellite Image - Year 2"] --> C
    C --> D["GIS Change Detection"]
    D --> E["Built-up Area Comparison"]
    E --> F["Urban Sprawl Map"]
```

### 2. Site Suitability Analysis

Site suitability analysis is the process of identifying the most appropriate geographical locations for a particular activity or development.

Examples:
- Selecting a location for a hospital.
- Finding suitable land for industries.
- Selecting a site for a school.
- Planning residential areas.

### Factors Used in Site Suitability Analysis

1. Land use and land cover.
2. Distance from roads.
3. Slope and elevation.
4. Soil characteristics.
5. Distance from water bodies.
6. Population density.
7. Environmental restrictions.

### GIS-based suitability workflow

```mermaid
flowchart TD
    A["Road Map"] --> E["GIS Overlay Analysis"]
    B["Land Use Map"] --> E
    C["Slope Map"] --> E
    D["Population Map"] --> E
    E --> F["Suitability Score"]
    F --> G["Suitable Site Selection"]
```

### Example

To select a suitable hospital location, GIS can combine:
- Areas with high population.
- Good road connectivity.
- Appropriate land-use zones.
- Sufficient distance from restricted or hazardous areas.

The resulting suitability map helps planners compare potential locations.

**Conclusion:** Remote sensing helps monitor urban growth, while GIS supports change detection and site suitability analysis. Together, they contribute to planned and sustainable urban development.

---

## Q10. Discuss the integration of remote sensing and GIS in natural resource information systems with suitable examples.

### Definition

A Natural Resource Information System (NRIS) is a system used to collect, store, manage, analyze, and display information related to natural resources such as land, water, forests, soil, and minerals.

Remote sensing and GIS are important technologies for developing and maintaining such systems.

### Role of Remote Sensing

Remote sensing provides information about natural resources through satellite and aerial observations.

It helps in:
1. Forest cover monitoring.
2. Land-use and land-cover mapping.
3. Water body identification.
4. Soil and geological mapping.
5. Agricultural monitoring.
6. Monitoring environmental changes.

### Role of GIS

GIS integrates remote sensing information with other geographic datasets.

It helps in:
1. Spatial database management.
2. Mapping resource distribution.
3. Analyzing changes over time.
4. Identifying resource-rich areas.
5. Supporting conservation and planning.
6. Generating thematic maps and reports.

### Integration Process

```mermaid
flowchart TD
    A["Remote Sensing Data"] --> D["Data Processing"]
    B["GPS and Field Surveys"] --> D
    C["Existing Resource Records"] --> E["GIS Database"]
    D --> E
    E --> F["Spatial Analysis"]
    F --> G["Natural Resource Maps"]
    G --> H["Monitoring and Planning"]
    H --> I["Sustainable Resource Management"]
```

### Applications of Integrated RS and GIS

#### 1. Forest Resource Management

- Mapping forest cover.
- Detecting deforestation.
- Monitoring forest degradation.
- Identifying areas for afforestation.

#### 2. Water Resource Management

- Mapping rivers, lakes, and reservoirs.
- Monitoring changes in water bodies.
- Identifying groundwater potential areas.
- Supporting watershed planning.

#### 3. Agricultural Resource Management

- Crop identification.
- Crop health monitoring.
- Irrigation planning.
- Agricultural land mapping.

#### 4. Soil Resource Management

- Soil type mapping.
- Soil erosion assessment.
- Land capability analysis.
- Identifying degraded land.

#### 5. Mineral Resource Management

- Geological mapping.
- Identifying lineaments and structural features.
- Supporting mineral exploration.

### Example

A forest department can use satellite images to prepare forest-cover maps and GIS to combine them with:
- Forest boundaries.
- Roads.
- Wildlife habitats.
- Protected areas.
- Field survey information.

This helps monitor forest changes and plan conservation activities.

### Benefits

- Updated natural resource information.
- Better monitoring of environmental changes.
- Improved resource planning.
- Support for conservation.
- Better decision-making.
- Sustainable use of natural resources.

**Conclusion:** Integration of remote sensing and GIS provides an effective framework for developing natural resource information systems. It supports monitoring, analysis, conservation, and sustainable management of land, water, forests, and other resources.


