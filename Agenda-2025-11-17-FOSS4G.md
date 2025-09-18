Date/time/Location: [2025-11-17, 13:30-16:30 (Pacific/Auckland), Room WF610](https://talks.osgeo.org/foss4g-2025/talk/XD8Z8K)

- 13:00: team to convene to setup and ensure no technical issues
- **13:30: start, welcome, workshop team introductions, schedule**
- 13:35: workshop setup (Docker, workshop download)
- 13:55:
  - Section 1. Introduction: @tomkralidis et. al.
  - Section 2. Geometry: TBD
  - Section 3. Projections: TBD
  - Section 4. Vector data: TBD
- **14:45: 15 minute break**
  - Section 5. Raster data: TBD
  - Section 6. Data analysis: TBD
  - Section 7. Visualization: TBD
  - Section 8. Metadata: TBD
- **15:30: 15 minute break**
  - ~Section 9. Publishing: TBD~
  - Section 10. Remote data: TBD
  - Section 11. Emerging technology and trends: @tomkralidis
  - Section 12. Conclusion: @tomkralidis et. al.
- **17:00: close**

# Note to participants (sent 7 days before, after release tag)


Dear Doing Geospatial in Python workshop participant:

Please see https://geopython.github.io/geopython-workshop for details on how to setup the workshop before you attend.

A Gitter channel exists at https://gitter.im/geopython/geopython-workshop for discussion and live support from the developers of the workshop.

The workshop uses Jupyter Notebooks. Jupyter is an interactive development environment suitable for documenting and reproducing workflows using live code.

As the installation of all dependencies on all platforms (Windows, Mac, Linux) can be quite involved and complex this workshop provides all components within a Docker image.

The core requirement is to have Docker and Docker Compose installed on the system. Once you have Docker and Docker Compose installed you will be able to install the workshop without any other dependencies.

In the interest of time, and to save bandwidth, please ensure the following are complete before the workshop:

- download Docker and Docker Compose
- download the workshop zipfile from https://github.com/geopython/geopython-workshop/releases/tag/1.7

Once you have the workshop downloaded, ensure you have the required Docker images pulled to your system:

```bash
cd workshop
docker compose pull
```

Thank you and see you at the workshop!

Doing Geospatial in Python workshop team FOSS4G 2025

## Team

- Tom
- Just
- Paul
- Luís
- Seth
