I used this sh script in Xcode's Build Phases, before Compile Sources:


(cat ./Lib/Generate.swift ; echo 'Generate.all()') | \
DEVELOPER_DIR="$DEVELOPER_DIR" \
xcrun --sdk macosx \
"$TOOLCHAIN_DIR/usr/bin/"swift -

Tested in Xcode 10.1, Swift 4.2