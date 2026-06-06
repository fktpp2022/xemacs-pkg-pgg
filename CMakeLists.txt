# pgg - Emacs interface to various PGP implementations.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-pgg VERSION 1.10 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_pgg "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME pgg
  VERSION 1.10
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base fsf-compat edebug ecrypto
  MAINTAINER "Simon Josefsson <simon@josefsson.org>"
  AUTHOR_VERSION 0.1

  ELCS
    pgg.elc pgg-def.elc pgg-parse.elc pgg-gpg.elc pgg-pgp.elc pgg-pgp5.elc

  EXTRA_SOURCES README

  STANDARD_DOCS
)
