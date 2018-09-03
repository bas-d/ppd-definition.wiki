## Root
The root of the ppd contains a single `ppds` array, which contains 1 or more `ppd`-elements. Keyn currently only uses the first element. 

## ppd-element
A `ppd`-element always has the following required properties:
* `name`: The name of the PPD.
* `version`: The current PPD-version.
* `url`: The URL of this sites PPD. Note that the id of the ppd is calculated from this URL.

Furthermore, it may contain the following optional properties:
* `timestamp`: The last time this PPD was created or changed in Unix time.
* `properties`: These properties are used to generate password. They are explained in the chapter _Generating passwords_
* `service`: This property is used to describe how to automatically login or change passwords on a website and is further explained in the chapter _Service_
* `redirect`: If this PPD is a redirect-PPD, this value contains the URL of the main PPD. This property is mutually exclusive with the `service`-property.

## Main PPDs and redirect-PPDs
A PPD can either be a main PPD or a redirect PPD. Redirect-PPDs point to main PPDs, which allows to define multiple URLS for the same PPD. If a PPD is a redirect-PPD, the `redirect`-property contains the URL of the main PPD. An example of a redirect PPD:

```
{
  "ppds": [
    {
      "name": "LinkedIn",
      "redirect": "https://www.linkedin.com",
      "version": "1.0",
      "url": "https://nl.linkedin.com"
    }
  ]
}
```
