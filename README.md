# playing-with-BOMs
Understanding how to generate, consume, and manage SBOMs, highlighting the value of tools such as ```protobom```, ```bomctl```, and ```sbomit```


## bomctl
Basic install option for [bomctl](https://github.com/bomctl/bomctl) on MacOS via Brew package manager:
```
brew tap bomctl/bomctl && brew install bomctl
```

```
mkdir bom-test
cd bom-test
```

```
bomctl fetch https://raw.githubusercontent.com/bomctl/bomctl-playground/main/examples/bomctl-container-image/bomctl_bomctl_v0.3.0.cdx.json
```

```
bomctl list
```

#### CycloneDX
```
bomctl export urn:uuid:f360ad8b-dc41-4256-afed-337a04dff5db --format cyclonedx --encoding json > my-sbom.json
```

```
cat my-sbom.json
```

<img width="1506" height="904" alt="Screenshot 2026-06-06 at 19 56 42" src="https://github.com/user-attachments/assets/469a3cba-6353-40a5-af96-b5835f231da3" />


#### SPDX
```
bomctl export urn:uuid:f360ad8b-dc41-4256-afed-337a04dff5db --format spdx --encoding json > my-sbom2.json
cat my-sbom.json
```

<img width="1506" height="904" alt="Screenshot 2026-06-06 at 20 00 54" src="https://github.com/user-attachments/assets/f133d417-4dd0-476b-8316-b5a4db3dcc4d" />




