<h2>Prerequisite</h2>
Libtool, Autoconf, Automake, BLAS and Lapack libraries, and boost >= 1.53. GCC complier >=4.8 or clang (but only on Linux so far).<br />
In addition, scalapack is recommended for parallel builds. Note that MKL on Linux comes with an optimized scalapack library. DFT calculations require libxc.<br />
<br />
On Mac, you need to install Xcode using App Store, and activate the command-line tools (Xcode->Preference->Downloads->Command Line Tools). Then install [macports](http://www.macports.org), followed by git, gcc4.8 (type "sudo port install gcc48"), boost, and other tools. Please be aware that there are some issues on Mavericks that prevent from using macports' boost. The quickest fix is to build boost from its source using gcc. Note in addition that one needs to fix-include cdefs.h as noted on http://trac.macports.org/ticket/41033.<br /><br />
**Now CBLAS is required. The include path to cblas.h (or mkl_cblas.h) has to be included when you configure BAGEL.**<br /><br />


<h2>Configure and Compile</h2>
(Some of the contents can be out of date).<br /><br />

In order to compile BAGEL, first do the standard automake sequence:
> glibtoolize    (in Linux, "libtoolize" instead)<br />
> aclocal<br />
> autoconf<br />
> autoheader<br />
> automake -a<br />

then create an object directory where you compile the program
> mkdir obj<br />
> cd obj

then configure. Most likely old compilers won't work as bagel requires the C++11 standard. In addition, we need an appropriate flag to link boost (version >=1.53) and BLAS/Lapack libraries. A minimal set of configure options is:
> ../configure 'LDFLAGS=-L/opt/local/lib -lblas -llapack'

Most likely you need to add **'--with-include=-I/usr/path/to/cblas'**

<b>If you are a developer</b>, please make sure that your code can be compiled with
>../configure 'CXXFLAGS=-Wall -Wno-sign-compare -Wno-unused-local-typedefs -Wno-unused-function -Werror -O0 -g' 'LDFLAGS=-L/opt/local/lib -lblas -llapack'

Useful configure options:
> <strong>--with-mpi</strong>    turns on MPI (automatically detect mpicxx etc from PATH). Can specify your MPI implementation.<br />
> <strong>--enable-mkl</strong>    turns on MKL extensions, such as efficient matrix transposition. MKL libraries are automatically detected.<br />
> <strong>--enable-scalapack</strong>    will use ScaLapack (parallel Lapack). When --enable-mkl is specified, MKL's ScaLapack will be used.<br />
> <strong>--with-include</strong>   can be used to specify include paths. <br />
> <strong>--with-libxc</strong>   turn on the interface to libxc.

Here is an example (the release build on the Shiozaki group's cluster):
>../configure 'CXXFLAGS=-DNDEBUG -Wall -Wno-sign-compare -Wno-unused-local-typedefs -Wno-unused-function -Werror -O3 -mavx' '--with-mpi=mvapich' '--enable-mkl' '--with-include=-I/opt/intel/composerxe/mkl/include' '--enable-scalapack' '--enable-static' '-disable-shared'

<b>It is absolutely important to specify "-DNDEBUG" for release builds</b>, since there are some assert statements in time critical codes that have to be stripped out.

Finally you compile (or bake) BAGEL. This step can take some time.
> make -j4<br />
> make install (if you like to install it to system)

You are set!
> BAGEL <i>Your_PATH_to_BAGEL</i>/test/benzene_svp_mp2.in

<b>For developers</b>: There is a test program in the object directory TestSuite. Please run it every time you push your changes to the repository.
> make check<br />
> cd src (src in the object directory)<br />
> ./TestSuite --log_level=all

<h2>Optional features</h2>
<h3>LIBINT</h3>
BAGEL can use [the LIBINT library](http://sourceforge.net/p/libint/home/) by Edward Valeev (Virginia Tech). Although BAGEL's ERI is competitive, LIBINT is more efficient for gradient integrals than the native code in BAGEL (due to our laziness!).

LIBINT should be compiled with following options (Please see [the Libint Wiki](https://github.com/evaleev/libint/wiki#wiki-bagel) for details). Note that you might need to specify library and include paths as well.
> '--with-max-am=4' '--with-eri3-max-am=6' '--with-eri2-max-am=6' '--enable-eri3=1' '-enable-eri=1' '--enable-eri2=1' '--disable-unrolling' '--enable-generic-code' '--enable-contracted-ints' '--with-cartgauss-ordering=bagel' '--disable-eri3-pure-sh' '--disable-eri2-pure-sh'

Note that the last two flags above are not necessary if one uses only spherical basis sets.

On the BAGEL side, you need to configure with
> 'CXXFLAGS=-DLIBINT_INTERFACE -L/usr/local/libint/2.x.y-stable/lib -lint2'

You also need to have include paths (append the following to --with-include when you configure BAGEL)
> -I/usr/local/libint/2.x.y-stable/include/libint2 -I/usr/local/libint/2.x.y-stable/include

Latest LIBINT tested: 2.1.0 
evaleev/libint@2db7f0f646f8995aa4c5718f94033ec3a6b080a7