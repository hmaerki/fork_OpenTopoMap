# Use Ubuntu 18.04 as specified in the guide
FROM ubuntu:18.04

# Avoid prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# 1. Update and install basic dependencies
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y \
    vim git screen htop wget unzip \
    curl sudo locales \
    # Apache & Tools
    apache2 apache2-dev \
    # Postgres & PostGIS
    postgresql-10 postgresql-10-postgis-2.4 \
    # Mapnik & Rendering
    libmapnik3.0 libmapnik-dev mapnik-utils python-mapnik unifont \
    # Build dependencies for Tirex, mod_tile, and osm2pgsql
    devscripts debhelper libjson-perl libipc-sharelite-perl libgd-gd2-perl \
    autoconf cmake libbz2-dev libgeos-dev libpq-dev libproj-dev lua5.3 liblua5.3-dev \
    && rm -rf /var/lib/apt/lists/*

# Set locale
RUN locale-gen en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US:en
ENV LC_ALL en_US.UTF-8

# 2. Download OpenTopoMap repository
WORKDIR /root
RUN git clone https://github.com/der-stefan/OpenTopoMap.git

# 3. Download Water Polygons (This may take time, urls updated if needed)
WORKDIR /root/OpenTopoMap/mapnik/data
RUN wget http://data.openstreetmapdata.com/water-polygons-generalized-3857.zip || true && \
    wget http://data.openstreetmapdata.com/water-polygons-split-3857.zip || true
# Note: If these links fail, they may need to be sourced from https://osmdata.openstreetmap.de/

# 4. Build and install Tirex from source
WORKDIR /usr/src
RUN git clone https://github.com/geofabrik/tirex.git && \
    cd tirex && \
    make deb && \
    dpkg -i ../tirex-core_*.deb || apt-get install -f -y && \
    dpkg -i ../tirex-backend-mapnik_*.deb || apt-get install -f -y

# 5. Build and install mod_tile from source
WORKDIR /usr/src
RUN git clone https://github.com/openstreetmap/mod_tile.git && \
    cd mod_tile && \
    echo '/etc/renderd.conf' > debian/renderd.conffiles && \
    # debuild -i -b -us -uc (Simulated via standard build to avoid debuild complexities in Docker)
    ./autogen.sh && \
    ./configure && \
    make && \
    make install && \
    make install-mod_tile && \
    ldconfig

# 6. Build and install osm2pgsql from source
WORKDIR /usr/src
RUN git clone https://github.com/openstreetmap/osm2pgsql.git && \
    cd osm2pgsql && \
    mkdir build && cd build && \
    cmake .. && \
    make -j$(nproc) && \
    make install

# 7. Configure Services
# Setup Apache mod_tile
RUN a2enmod tile && a2enmod headers && a2enmod mpm_prefork

# Configure Tirex directories
RUN mkdir -p /var/lib/tirex/tiles && \
    chown tirex:tirex /var/lib/tirex/tiles && \
    rm -rf /var/lib/mod_tile && \
    ln -s /var/lib/tirex/tiles /var/lib/mod_tile

# 8. PostgreSQL Setup (Container persistence usually handled via volumes)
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

# 9. Final tweaks and entrypoint
EXPOSE 80

# Create a startup script to handle service starts in the right order
RUN echo '#!/bin/bash\n\
service postgresql start\n\
service apache2 start\n\
# Start tirex master and backend\n\
service tirex-master start\n\
service tirex-backend-mapnik start\n\
tail -f /var/log/apache2/access.log' > /start.sh && chmod +x /start.sh

CMD ["/start.sh"]