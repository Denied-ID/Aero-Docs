# Avatar items

The Marketplace holds hats, hair, faces, shirts, pants, and accessories. Authorized creators upload items on the Create page. Each item uses an immutable `aeroasset:` content ID for its mesh or image.

## Meshes and fitting

Hats, hair, and accessories use GLB files. Download the avatar fitting template on the upload page and fit each piece against the reference body. Aero preserves the authored node transforms, UVs, base-color materials, embedded textures, and body-part mappings.

The upload inspector lists each mesh node. Choose the body part it should follow. Every mapped node becomes a noncolliding attachment in games. It keeps its authored fit when the character moves, dies, or respawns.

Meshes can have at most 100,000 triangles. Textures larger than 4096x4096 are resized while preserving their aspect ratio. Base-color materials are supported. Normal, metallic, roughness, and emission maps are not included.

## Shirts, pants, and faces

These items use PNG or JPEG images instead of skinned garments. Download the shirt, pants, or face template on the upload page. Each template is a 640 x 640 canvas at 64 pixels per stud.

Shirts cover the torso and arms. Their template has a panel for every face of the torso and both arms. Pants cover the legs, with a panel for every face of both legs. The panels are named front, back, left, right, up, and down. Front is +Z, back is -Z, left is -X, right is +X, up is +Y, and down is -Y. Each body face samples its own panel, so artwork wraps around the part instead of stretching across the front.

Faces cover the front of the head. Their template uses one 128 x 64 front panel at the top left of the canvas.

## Interactive previews

Item pages and the upload preview use interactive 3D views. Drag to orbit and scroll or pinch to zoom. Reset view restores the camera.

Item mode shows the asset alone. Reference avatar mode shows it on the fitting body. Your avatar mode uses your saved colors and outfit. Catalog tiles and image fallbacks use engine-generated PNGs, so no custom cover upload is needed.

## Wearing items

Hats, hair, and accessories allow three worn items in each category. Shirts, pants, and faces allow one. Equipping a new shirt, pair of pants, or face replaces the previous one in that category. You can remove an individual item without clearing the rest of your outfit.

Owners can still wear an item after it goes off sale or becomes unlisted.

## Sale states

Creators control their own items and admins can control any item.

- On sale allows new purchases.
- Off sale and listed keeps the item in the catalog but stops new purchases.
- Off sale and unlisted hides it from the catalog and stops new purchases.

Deleting a creator account makes that creator's items off sale and unlisted. Existing owners keep access.

## Voting

Every signed-in account can like or dislike an item from its page. The vote buttons show the current like and dislike counts, and clicking your active choice clears your vote. One vote per account per item is stored, and the counts update immediately. Voting is separate from buying and owning an item.

## Event grants

Creators and admins can grant an item to a username. Duplicate grants do not create another ownership record.

Badge links need admin approval. An approved link grants the item to current and future badge holders. Removing a badge or its link stops future grants and preserves existing ownership.

Unique codes work once. Shared codes work up to a creator-set limit. Both support optional expiry and revocation. A code appears once when it is created. Later views show only its prefix and usage count.

Username, badge, and code grants create a card in the recipient's read-only official Aero conversation. These cards are separate from Aero notices.

## Reports

Use Report item on an item page or its tile menu. Explain the problem and attach evidence if it helps. The report opens a conversation in Messages where the reporter and admins can reply and follow its resolution.
