# Use Ubuntu 24.04
FROM ubuntu:24.04

# Avoid prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

### Update and install basic dependencies
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y \
    vim git screen htop wget unzip \
    curl sudo locales \
    # Apache & Tools
    apache2 apache2-dev \
    # Postgres & PostGIS
    postgresql-16 postgresql-16-postgis-3 \
    # Mapnik & Rendering
    libmapnik3.1t64 libmapnik-dev mapnik-utils python3-mapnik unifont \
    # Build dependencies for Tirex, mod_tile, and osm2pgsql
    devscripts debhelper libjson-perl libipc-sharelite-perl libgd-gd2-perl \
    autoconf cmake libbz2-dev libgeos-dev libpq-dev libproj-dev lua5.4 liblua5.4-dev \
    libiniparser-dev libcurl4-openssl-dev libmemcached-dev \
    libexpat1-dev nlohmann-json3-dev libboost-dev libboost-filesystem-dev libfmt-dev \
    && rm -rf /var/lib/apt/lists/*

# Set locale
RUN locale-gen en_US.UTF-8
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

### Download OpenTopoMap repository
WORKDIR /root
RUN git clone https://github.com/der-stefan/OpenTopoMap.git

### Download Water Polygons (This may take time, urls updated if needed)
WORKDIR /root/OpenTopoMap/mapnik/data
RUN wget https://osmdata.openstreetmap.de/download/water-polygons-generalized-4326.zip || true && \
    wget https://osmdata.openstreetmap.de/download/water-polygons-split-4326.zip || true
# Note: If these links fail, they may need to be sourced from https://osmdata.openstreetmap.de/

### Build and install Tirex from source
WORKDIR /usr/src
RUN git clone https://github.com/geofabrik/tirex.git && \
    cd tirex && \
    make && \
    make install

### Build and install mod_tile from source (uses CMake now)
WORKDIR /usr/src
RUN git clone https://github.com/openstreetmap/mod_tile.git && \
    cd mod_tile && \
    mkdir build && cd build && \
    cmake .. && \
    make -j$(nproc) && \
    make install && \
    ldconfig

### Build and install osm2pgsql from source
WORKDIR /usr/src
RUN git clone https://github.com/openstreetmap/osm2pgsql.git && \
    cd osm2pgsql && \
    mkdir build && cd build && \
    cmake .. && \
    make -j$(nproc) && \
    make install

### Configure Services
# Setup Apache mod_tile
RUN a2enmod tile && a2enmod headers && a2dismod mpm_event && a2enmod mpm_prefork

# Configure Tirex directories and renderer
RUN id tirex 2>/dev/null || useradd -r -s /usr/sbin/nologin tirex && \
    mkdir -p /var/lib/tirex/tiles /run/tirex /var/log/tirex && \
    chown tirex:tirex /var/lib/tirex/tiles /run/tirex /var/log/tirex && \
    rm -rf /var/lib/mod_tile && \
    ln -s /var/lib/tirex/tiles /var/lib/mod_tile

# Install OpenTopoMap tirex configuration
RUN cp /root/OpenTopoMap/mapnik/conf/tirex.conf /etc/tirex/tirex.conf && \
    cp /root/OpenTopoMap/mapnik/conf/renderer/mapnik.conf /etc/tirex/renderer/mapnik.conf && \
    mkdir -p /etc/tirex/renderer/mapnik && \
    cp /root/OpenTopoMap/mapnik/conf/renderer/mapnik/opentopomap.conf /etc/tirex/renderer/mapnik/opentopomap.conf && \
    # Fix paths in configs for this container
    sed -i 's|/home/osmfreund/OpenTopoMap|/root/OpenTopoMap|g' /etc/tirex/renderer/mapnik/opentopomap.conf && \
    sed -i 's|/usr/lib/tirex/backends/mapnik|/usr/libexec/tirex-backend-mapnik|g' /etc/tirex/renderer/mapnik.conf && \
    sed -i 's|plugindir=/usr/lib/mapnik/3.0/input|plugindir=/usr/lib/mapnik/3.1/input|g' /etc/tirex/renderer/mapnik.conf && \
    mkdir -p /var/lib/tirex/tiles/opentopomap

### PostgreSQL Setup (Container persistence usually handled via volumes)
# We modify the config to allow local connections for the 'osmuser' and 'tirex'
USER postgres
RUN /etc/init.d/postgresql start && \
    psql --command "CREATE USER osmuser WITH SUPERUSER;" && \
    psql --command "CREATE USER tirex;" && \
    createdb -O osmuser gis && \
    psql -d gis -c "CREATE EXTENSION postgis;" && \
    psql -d gis -c "GRANT SELECT ON ALL TABLES IN SCHEMA public TO tirex;" && \
    /etc/init.d/postgresql stop

USER root

### Final tweaks and entrypoint
EXPOSE 80

# Create a startup script to handle service starts in the right order
RUN echo '#!/bin/bash\n\
mkdir -p /run/tirex && chown tirex:tirex /run/tirex\n\
service postgresql start\n\
service apache2 start\n\
# Start tirex master and backend\n\
su -s /bin/sh tirex -c "/usr/bin/tirex-master &"\n\
su -s /bin/sh tirex -c "/usr/libexec/tirex-backend-mapnik &"\n\
tail -f /var/log/apache2/access.log' > /start.sh && chmod +x /start.sh

CMD ["/start.sh"]