library(sf)
library(here)
st_layers(here("R", "wk4", "prac3_data", "gadm36_AUS.gpkg"))

Ausoutline <- st_read(here("R", "wk4", "prac3_data", "gadm36_AUS.gpkg"), 
                      layer='gadm36_AUS_0')

library(sf)
st_crs(Ausoutline)$proj4string

Ausoutline <- st_read(here("R", "wk4", "prac3_data", "gadm36_AUS.gpkg"), 
                      layer='gadm36_AUS_0') %>% 
  st_set_crs(4326)

AusoutlinePROJECTED <- Ausoutline %>%
  st_transform(.,3112)

print(AusoutlinePROJECTED)

AusoutlineSP <- Ausoutline %>%
  as(., "Spatial")

AusoutlineSF <- AusoutlineSP %>%
  st_as_sf()




install.packages("rgdal")

library(raster)
jan<-raster(here("R", "wk4", "prac3_data", "wc2.1_5m_tavg" , "wc2.1_5m_tavg_01.tif"))
# have a look at the raster layer jan
plot(jan)

# set the proj 4 to a new object
newproj<-"+proj=moll +lon_0=0 +x_0=0 +y_0=0 +ellps=WGS84 +datum=WGS84 +units=m +no_defs"
# get the jan raster and give it the new proj4
pr1 <- jan %>%
  projectRaster(., crs=newproj)
plot(pr1)

dir_base = "C:/Users/KiBae/Documents/R/wk4/prac3_data"
library(fs)
dir_info(here(dir_base, "wc2.1_5m_tavg/"))

library(tidyverse)
listfiles<-dir_info(here(dir_base,"wc2.1_5m_tavg/")) %>%
  filter(str_detect(path, ".tif")) %>%
  dplyr::select(path)%>%
  pull()

listfiles 



worldclimtemp <- listfiles %>%
  stack()

#have a look at the raster stack
worldclimtemp


worldclimtemp[[1]]


month <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun", 
           "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")

names(worldclimtemp) <- month


worldclimtemp$Jan



site <- c("Brisbane", "Melbourne", "Perth", "Sydney", "Broome", "Darwin", "Orange", 
          "Bunbury", "Cairns", "Adelaide", "Gold Coast", "Canberra", "Newcastle", 
          "Wollongong", "Logan City" )
lon <- c(153.03, 144.96, 115.86, 151.21, 122.23, 130.84, 149.10, 115.64, 145.77, 
         138.6, 153.43, 149.13, 151.78, 150.89, 153.12)
lat <- c(-27.47, -37.91, -31.95, -33.87, 17.96, -12.46, -33.28, -33.33, -16.92, 
         -34.93, -28, -35.28, -32.93, -34.42, -27.64)
#Put all of this inforamtion into one list 
samples <- data.frame(site, lon, lat, row.names="site")
# Extract the data from the Rasterstack for all points 
AUcitytemp<- raster::extract(worldclimtemp, samples)


Aucitytemp2 <- AUcitytemp %>% 
  as_tibble()%>% 
  add_column


plot(Aucitytemp2)

Perthtemp <- Aucitytemp2 %>%
  filter(site=="Sydney")

plot(Ausoutline$geom)

plot(Ausoutline)

crs(worldclimtemp)

Austemp <- Ausoutline %>%
  crop(worldclimtemp,.)

plot(Austemp)

