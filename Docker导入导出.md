* 若是只想备份images，使用save、load即可
* 若是在启动容器后，容器内容有变化，需要备份，则使用export、import
## docker save
`docker save [options] images [images]`
`docker save -o mysql1.tar c7109f74d339`

## docker load
`docker load [options]`
`docker load -i mysql1.tar`

## docker export
`docker export [options] container`
`docker export -o redis1.tar c7109f74d339 `

## docker import
`docker import [options] [repsository:tag]`
`docker import redis1.tar nginx:imp`







