# Package up the temp tools

The following command packages up the entire set of temporary tools we have created so far:

```sh
fakeroot tar cf $BUILDROOT/build/tools.tar --owner=0 --group=0 \
             -C $BUILDROOT --exclude="./build"   \
                           --exclude="./build/*" \
                           --exclude="./tools"   \
                           --exclude="./tools/*" .
```

Now we can use `tar`'s ability to concatenate archives to merge the tools into the skeleton root filesystem tree created by the `filesystem` package:

```sh
tar --concatenate --file=$BUILDROOT/build/filesystem.tar \
                         $BUILDROOT/build/tools.tar
```

If you now list the members of the `filesystem.tar` archive, you can see it contains a full root filesystem tree along with all of the temporary tools and libraries we have built so far:

```sh
tar tf $BUILDROOT/build/filesystem.tar
```
