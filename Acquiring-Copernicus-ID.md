Go to the Copernicus [dashboard](https://shapps.dataspace.copernicus.eu/dashboard/#/).
If you don't yet have an account, create one.  
![image](https://github.com/user-attachments/assets/5f6c42c9-0003-4aa2-be2d-e086110a6e1a)

Then create a new configuration.  
![image](https://github.com/user-attachments/assets/a317a946-5b50-475b-ab36-d40266be3dff)

Choose "Simple Sentinel-2 L2A template".  
![image](https://github.com/user-attachments/assets/8a3b9c40-5585-4d73-8103-f097a2dfbefa)

Toggle off "Show warnings" and "Show logo" and then click "Save".  
![image](https://github.com/user-attachments/assets/fb95d1a7-acf8-4b1e-91ce-28ff4b73e0cb)

You should have a layer with "ID: TRUE_COLOR", nothing else needs to be done here.  
![image](https://github.com/user-attachments/assets/7a3e85e6-7484-44b3-8241-752c50ad770a)

Get the instance ID from the "Service endpoints" field.  
![image](https://github.com/user-attachments/assets/7339bd4e-4bdb-4e27-8775-021e3b85453d)

Go to the project root and create a new `.env` file, it must be at the same level as the `.git` directory. Then put your instance ID in there like so:
```env
COPERNICUS_INSTANCE_ID=8676f59d-b82c-4395-9698-7544ee13841c
```