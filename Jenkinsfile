def buildProfile = new org.mcafee.orbitbuild()
env.BUILDVERSION = "0.0.0"
env.DEBUGLEVEL = 4

properties([
    
])

node('pypeline') {
    prebuild {
        buildProfile.addGIT(
            project: 'daragh-okeeffe/dev',
            instance: 'shared',
            branch: 'main',
            target: 'target',
        )
    }
    compile {
        dir("target/single") {
            qwietAI([branch: "main"])
        }
    }
    delivery {
        println 'Delivery!'
    }
}