Date/time/Location: [2025-07-15, 09:00-13:00 (Europe/Sarajevo), Room PA11](https://talks.osgeo.org/foss4g-europe-2025-workshops/talk/9JK3TC)

> Note: first name of section is lead

- 8:30: team to convene to setup and ensure no technical issues
- **9:00: start, welcome, workshop team introductions, schedule**
- 9:05: workshop setup (Docker, workshop download)
- 9:25:
  - Section 1. Introduction: @tomkralidis et. al.
  - Section 2. Geometry: @justb4 @geographika
  - Section 3. Projections: @ldesousa @justb4
  - Section 4. Vector data: @justb4 @geographka
- **10:45: 15 minute break**
- 11:00
  - Section 5. Raster data: @ldesousa @pvgenuchten
  - Section 6. Data analysis: @tomkralidis @pvgenuchten
  - Section 7. Visualization: @pvgenuchten @tomkralidis
  - Section 8. Metadata: @tomkralidis @pvgenuchten
- **12:00: 10 minute break**
- 12:10
  - ~Section 9. Publishing: TBD~
  - Section 10. Remote data: @geographika @pvgenuchten
  - Section 11. Emerging technology and trends: @tomkralidis
  - Section 12. Conclusion: @tomkralidis et. al.
- **13:00: close**

# Note to participants (sent 7 days before, after release tag)


Dear Doing Geospatial in Python workshop participant:

Please see https://geopython.github.io/geopython-workshop for details on how to setup the workshop before you attend.

A Gitter channel exists at https://gitter.im/geopython/geopython-workshop for discussion and live support from the developers of the workshop.

The workshop uses Jupyter Notebooks. Jupyter is an interactive development environment suitable for documenting and reproducing workflows using live code.

As the installation of all dependencies on all platforms (Windows, Mac, Linux) can be quite involved and complex this workshop provides all components within a Docker image.

The core requirement is to have Docker and Docker Compose installed on the system. Once you have Docker and Docker Compose installed you will be able to install the workshop without any other dependencies.

In the interest of time, and to save bandwidth, please ensure the following are complete before the workshop:

- download Docker and Docker Compose
- download the workshop zipfile from https://github.com/geopython/geopython-workshop/releases/tag/1.5 .

Once you have the workshop downloaded, ensure you have the required Docker images pulled to your system:

```bash
cd workshop
docker compose pull
```

Thank you and see you at the workshop!

Doing Geospatial in Python workshop team FOSS4G Europe 2025

## Team

- Tom
- Just
- Paul
- Luís
- Seth
