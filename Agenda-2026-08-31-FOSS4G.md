Date/time/Location: [2026-08-31, 10:00-13:00 (Asia/Tokyo), Room 703](https://talks.osgeo.org/foss4g-2026-workshop/me/submissions/DZZ83Y)

> Note: first name of section is lead

- 9:30: team to convene to setup and ensure no technical issues
- **10:00: start, welcome, workshop team introductions, schedule**
- 10:05: workshop setup (Docker, workshop download)
- 10:25:
  - Section 1. Introduction: @tomkralidis et. al.
  - Section 2. Geometry: ~@webb-ben~ @pascallike
  - Section 3. Projections: @ldesousa; ~@webb-ben~
  - Section 4. Vector data: @pascallike; @ldesousa
- **11:30: 15 minute break**
- 11:45
  - Section 5. Raster data: @ldesousa
  - Section 6. Data analysis: @doublebyte1; ~@webb-ben~
  - Section 7. Visualization: @doublebyte1
  - Section 8. Metadata: @tomkralidis; @ldesousa
- **12:00: 10 minute break**
- 12:10
  - ~Section 9. Publishing: TBD~
  - ~Section 10. Remote data: TBD~
  - Section 11. Emerging technology and trends: @tomkralidis
  - Section 12. Conclusion: @tomkralidis et. al.
- **13:00: close**

# Note to participants (sent 7 days before, after release tag)


Dear Doing Geospatial in Python workshop participant:

Please see https://geopython.github.io/geopython-workshop for details on how to setup the workshop before you attend.  You are also invited to take part in the pre-workshop survey at https://sn80uo0zmbg.typeform.com/to/zDZhN8n1 in order for us to have a better idea of your background and workshop goals.

A Gitter channel exists at https://gitter.im/geopython/geopython-workshop for discussion and live support from the developers of the workshop.

The workshop uses Jupyter Notebooks. Jupyter is an interactive development environment suitable for documenting and reproducing workflows using live code.

As the installation of all dependencies on all platforms (Windows, Mac, Linux) can be quite involved and complex this workshop provides all components within a Docker image.

The core requirement is to have Docker and Docker Compose installed on the system. Once you have Docker and Docker Compose installed you will be able to install the workshop without any other dependencies.

In the interest of time, and to save bandwidth, please ensure the following are complete before the workshop:

- download Docker and Docker Compose
- download the workshop zipfile from https://github.com/geopython/geopython-workshop/releases/tag/1.9

Once you have the workshop downloaded, ensure you have the required Docker images pulled to your system:

```bash
cd workshop
docker compose pull
```

Note that you can also use GitHub Codespaces as an alternative option.  More information on GitHub Codespaces can be found at https://github.com/geopython/geopython-workshop/blob/master/web/docs/index.md#github-codespaces

Thank you and see you at the workshop!

Doing Geospatial in Python workshop team FOSS4G 2026

## Team

- Tom
- Joana
- ~Luis C~
- Luís S
- ~Jorge~
- ~Ben~
- Antonio